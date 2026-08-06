# IntelliTect.TestTools.Selenate — Complete Internals
### Line-by-line source walkthrough of the Selenium wrapper, for interviews

> **Source**: `AvistaCode/Intellitect Selenate/TestTools.Selenate/`
> (GitHub: `IntelliTect/TestTools.Selenate`, `netstandard2.0`, `TreatWarningsAsErrors`,
> `GenerateDocumentationFile`, dep: `Selenium.WebDriver 4.13.1`, 3.x line per the deploy workflow's
> `baseVersion: 3.0.0`)
>
> **Everything here is read from source.** Companion documents:
> [INTELLITECT-TESTFRAMEWORK-INTERNALS.md](INTELLITECT-TESTFRAMEWORK-INTERNALS.md) (the test engine) and
> [SELENATE-TESTFRAMEWORK-GUIDE.md](SELENATE-TESTFRAMEWORK-GUIDE.md) (how Avista uses both).
>
> **Version note:** the checked-out source differs in three specific places from the
> `IntelliTect.TestTools.Selenate.dll` **3.1.0.6** binary sitting in
> `Selenium/Avista.Web.IntegrationTests/bin/Debug/net48/`. See [§11](#11-version-drift-source-vs-the-3106-binary)
> — it matters, because Avista's code calls both API shapes.

---

## Contents

1. [1,019 lines, 7 types, one idea](#1-1019-lines-7-types-one-idea)
2. [The core idea: handlers are locator descriptors, not elements](#2-the-core-idea)
3. [`HandlerBase` — timeouts, polling, and the wait factory](#3-handlerbase)
4. [`ElementBase` — locator + search context](#4-elementbase)
5. [`ElementHandler` — every method, and its exact retry set](#5-elementhandler)
6. [The ignored-exception table (source-exact)](#6-the-ignored-exception-table)
7. [Return `bool` vs throw — the two failure styles](#7-return-bool-vs-throw)
8. [`ElementsHandler` — collections and the index-generating iterator](#8-elementshandler)
9. [`DriverHandler` — session-level operations](#9-driverhandler)
10. [`WebDriverFactory` — the browser options you inherit](#10-webdriverfactory)
11. [Version drift: source vs the 3.1.0.6 binary](#11-version-drift-source-vs-the-3106-binary)
12. [Advantages over raw Selenium / classic POM](#12-advantages-over-raw-selenium--classic-pom)
13. [Limitations and escape hatches](#13-limitations-and-escape-hatches)
14. [Patterns used](#14-patterns-used)
15. [Idiomatic usage, from the official examples](#15-idiomatic-usage-from-the-official-examples)
16. [Diagrams](#16-diagrams)
17. [Interview Q&A](#17-interview-qa)
18. [Cheat sheet](#18-cheat-sheet)

---

## 1. 1,019 lines, 7 types, one idea

```
IntelliTect.TestTools.Selenate/
├── ElementHandler.cs     387 lines   single-element interactions (the bulk of the value)
├── DriverHandler.cs      217 lines   session-level: navigate, windows, frames, alerts, screenshots
├── ElementsHandler.cs    203 lines   collections
├── HandlerBase.cs         80 lines   timeout / polling / DefaultWait factory
├── WebDriverFactory.cs    75 lines   browser construction
├── ElementBase.cs         32 lines   locator + search context
└── BrowserType.cs         25 lines   enum
                         ─────
                          1,019 lines
```

```
        HandlerBase                      WrappedDriver, Timeout, PollingInterval, Wait
        ├── DriverHandler                navigate / windows / frames / alerts / screenshot
        └── ElementBase                  Locator (By), SearchContext (ISearchContext)
            ├── ElementHandler           Click, SendKeys, Clear, Text, GetAttribute, WaitFor*
            └── ElementsHandler          ContainsText, GetElementHandlers, Get*WebElement(s)

        WebDriverFactory(BrowserType) → IWebDriver
        enum BrowserType { Chrome, HeadlessChrome, Firefox, Edge }
```

> **The one idea:** *"Never hold an `IWebElement`. Hold the instructions for finding one, and re-run
> those instructions inside a retry loop every time you act."* Everything else in the library follows.

---

## 2. The core idea

### Classic POM — resolve now, hold a reference

```csharp
// This is the commented-out fossil in Avista's Selenium/**/Components/NavigationBar.cs
public IWebElement SignInLink => Browser.FindElement(By.CssSelector("div[data-set='signin']>a.site-signin"));
public bool OpenSearchBox()
{
    this.SearchElement.Click();
    System.Threading.Thread.Sleep(1000);   // ← the smell this library exists to remove
    return SearchBox.Displayed;
}
```

Accessing the property performs a `FindElement` **immediately** and hands back a live reference bound to
one node in one version of the DOM. Any re-render invalidates it → `StaleElementReferenceException`. And
because there's no built-in waiting, you either write a `WebDriverWait` at every call site or you sleep.

### Selenate — describe now, resolve at the moment of action

```csharp
public ElementHandler EmailAddress => new ElementHandler(_Driver, By.Id("sign-in-email-field"));
```

The handler stores four things — `WrappedDriver`, `Locator`, `Timeout`, `PollingInterval` — and touches
the browser **zero** times. Every action then does its own find, inside a wait:

```csharp
public void Click()
{
    IWait<IWebDriver> wait = ElementWait();
    wait.IgnoreExceptionTypes(/* … */);
    wait.Until(_ =>
    {
        SearchContext.FindElement(Locator).Click();     // ← re-found on EVERY poll
        return true;
    });
}
```

Three consequences:

1. **`StaleElementReferenceException` cannot leak** from a single-shot interaction — the reference is
   never held across a re-render. If the DOM changes mid-poll, the next poll re-finds it.
2. **Waiting is not something you remember to do.** It's the only way the API works.
3. **Handler properties are free.** Avista declares **1,334** `ElementHandler` properties across 83 page
   objects; none of them cost anything until used. That's what makes a fully-declared page object cheap.

---

## 3. `HandlerBase`

```csharp
public class HandlerBase
{
    public HandlerBase(IWebDriver driver)
    {
        if (driver is null) throw new ArgumentNullException(nameof(driver));
        WrappedDriver = driver;
    }

    public IWebDriver WrappedDriver { get; }                                   // public escape hatch
    protected TimeSpan Timeout { get; set; } = TimeSpan.FromSeconds(15);       // ← DEFAULT 15s
    protected TimeSpan PollingInterval { get; set; } = TimeSpan.FromMilliseconds(100);  // ← DEFAULT 100ms

    protected DefaultWait<IWebDriver> Wait =>
        new(WrappedDriver) { Timeout = Timeout, PollingInterval = PollingInterval };

    protected T SetTimeout<T>(TimeSpan timeout) where T : HandlerBase
    {
        if (timeout.TotalMilliseconds <= 0)
            throw new ArgumentOutOfRangeException(nameof(timeout), "Please provide a positive value.");
        Timeout = timeout;
        return (T)this;                                        // ← the fluent trick
    }

    protected T SetPollingInterval<T>(TimeSpan pollingInterval) where T : HandlerBase { /* same shape */ }
}
```

Four things to notice:

**Defaults: 15 seconds timeout, 100 ms polling.** So an operation makes up to ~150 attempts before
giving up. `Assertions.SetDefaultExpectTimeout(15000)` in Avista's `PlaywrightFactory` was chosen to
match, keeping the two browser stacks behaviourally consistent.

**`Wait` is an expression-bodied property, so every access constructs a *fresh* `DefaultWait`.** That's
deliberate: `IgnoreExceptionTypes` mutates the wait, so each operation needs a clean one. If `Wait` were
a cached field, `Click()`'s ignore-list would bleed into `Text()`.

**`protected T SetTimeout<T>(...) where T : HandlerBase` returning `(T)this`** is the generic
self-type trick that makes the fluent API work across the hierarchy without covariant return types
(unavailable in `netstandard2.0` / C# 8). Each subclass provides a thin public wrapper that pins `T`:

```csharp
// ElementHandler
public ElementHandler SetTimeout(TimeSpan t)  => SetTimeout<ElementHandler>(t);
public ElementHandler SetTimeoutSeconds(int s) => SetTimeout<ElementHandler>(TimeSpan.FromSeconds(s));
// DriverHandler
public DriverHandler SetTimeout(TimeSpan t)   => SetTimeout<DriverHandler>(t);
```

That's why `.SetTimeoutSeconds(60).WaitForEnabled()` type-checks — the setter returns `ElementHandler`,
not `HandlerBase`.

**`Timeout`/`PollingInterval` are `protected`, `WrappedDriver` is `public`.** You cannot *read* a
handler's timeout from outside, but you can always reach the raw driver. That asymmetry is a deliberate
statement: the wrapper hides its own mechanics but never hides Selenium.

Guard clauses reject non-positive timeouts (`<= 0 ms`) with `ArgumentOutOfRangeException` — no accidental
zero-timeout, no infinite wait.

---

## 4. `ElementBase`

```csharp
public class ElementBase : HandlerBase
{
    public ElementBase(IWebDriver driver, By locator) : base(driver)
    {
        Locator = locator;
        SearchContext = driver;              // ← default context is the whole document
    }

    public By Locator { get; protected set; }
    protected ISearchContext SearchContext { get; set; }
}
```

32 lines, and the second one is the interesting part. `SearchContext` defaults to the driver but is an
`ISearchContext` — which `IWebElement` and `ShadowRoot` also implement. That's the single hook enabling:

- **element-scoped locators** — search within a parent element;
- **shadow-DOM traversal** — the official example:

```csharp
public ElementHandler ShadowRootElement => new ElementHandler(Driver, By.CssSelector("my-paragraph"));
public ISearchContext ShadowRootContext => ShadowRootElement.GetWebElement().GetShadowRoot();
public ElementHandler OriginalText =>
    new ElementHandler(Driver, By.CssSelector("slot[name='my-text']")).SetSearchContext(ShadowRootContext);
```

`Locator` has a `protected set`, which is why the public `SetLocator(By)` exists — the same handler can
be re-pointed. Avista's `GetDynamicElement` uses this pattern to build handlers from templated locators
at run time.

---

## 5. `ElementHandler`

387 lines, and every action follows the identical five-line template:

```csharp
public void SomeAction()
{
    IWait<IWebDriver> wait = ElementWait();          // 1. fresh wait (+ optional blanket ignore)
    wait.IgnoreExceptionTypes(/* the set for THIS operation */);   // 2. per-operation retry policy
    wait.Until(_ =>                                  // 3. poll until success or timeout
    {
        SearchContext.FindElement(Locator)./* do the thing */;      // 4. RE-FIND every attempt
        return true;                                 // 5. truthy = done
    });
}
```

### 5.1 `ElementWait()` and `IgnoreAllWebdriverExceptions`

```csharp
private bool _IgnoreExceptions;

public ElementHandler IgnoreAllWebdriverExceptions(bool shouldIgnoreExceptions = true)
{
    _IgnoreExceptions = shouldIgnoreExceptions;
    return this;
}

private IWait<IWebDriver> ElementWait()
{
    IWait<IWebDriver> wait = Wait;                                 // fresh DefaultWait
    if (_IgnoreExceptions) wait.IgnoreExceptionTypes(typeof(WebDriverException));
    return wait;
}
```

`WebDriverException` is the **base** of nearly every Selenium exception, so this is a blanket "retry
anything" switch. The XML doc says *"This should be used as sparingly as possible."* Avista uses it
**zero times** across ~1,300 element declarations — worth mentioning, because it shows the per-operation
sets are sufficient in practice.

### 5.2 The action methods

```csharp
public void Click()                     // ignores 5 exception types (incl. ElementClickIntercepted)
public void SendKeys(string text)       // ignores 5
public void Clear()                     // ignores 3
public string Text()                    // ignores 4, returns element.Text
public string GetAttribute(string name) // ignores 3, returns element.GetAttribute(name)
```

Each is the template above. `Text()` and `GetAttribute()` return the value from inside `Until`, so the
wait retries until the read succeeds.

> **Note a real subtlety:** `Text()` retries until it can *read* the text — it does **not** retry until
> the text is non-empty or matches something. `wait.Until` treats `""` as a successful result for a
> `string`-returning function (only `null` and `false` are falsy). So a freshly-rendered element that is
> present but not yet populated returns `""` immediately. When you need "wait until the text says X", use
> `ElementsHandler.ContainsText(...)`, or wait on a state first.

### 5.3 `GetWebElement()` — the deliberate exit from the retry world

```csharp
public IWebElement GetWebElement()
{
    IWait<IWebDriver> wait = ElementWait();
    wait.IgnoreExceptionTypes(typeof(NoSuchElementException), typeof(StaleElementReferenceException));

    return wait.Until(_ =>
    {
        IWebElement elem = SearchContext.FindElement(Locator);
        if (elem.Displayed) return elem;      // ← also waits for VISIBILITY
        return null;                          // null = keep polling
    });
}
```

Two things: it waits for the element to be **displayed**, not merely present. And the XML doc is explicit
about the cost:

```
/// Subsequent actions will not automatically retry on the returned IWebElement.
```

So `GetWebElement()` is the doorway back to plain Selenium — needed for `SelectElement`, `Actions`,
`GetShadowRoot()`, element size/location — and **the returned reference can go stale like any other**.
Rule: use it, act immediately, never cache it in a field.

Avista uses it exactly this way:

```csharp
public SelectElement MultiAccountDropdown => new SelectElement(MultiAccountElement.GetWebElement());
```

…and the official example does the same for drag-and-drop via `Actions`.

### 5.4 The four state waits — and why their retry sets differ

```csharp
public bool WaitForDisplayed()
{
    IWait<IWebDriver> wait = ElementWait();
    wait.IgnoreExceptionTypes(typeof(NoSuchElementException), typeof(StaleElementReferenceException));
    try { return wait.Until(_ => SearchContext.FindElement(Locator).Displayed); }
    catch (WebDriverTimeoutException ex) when (ex.InnerException is not StaleElementReferenceException)
    { return false; }                       // ← exception FILTER, not a plain catch
}

public bool WaitForNotDisplayed()
{
    IWait<IWebDriver> wait = ElementWait();
    wait.IgnoreExceptionTypes(typeof(StaleElementReferenceException));   // ← NoSuchElement NOT ignored
    try { return wait.Until(_ => !SearchContext.FindElement(Locator).Displayed); }
    catch (NoSuchElementException) { return true; }   // ← absence IS success
    catch (WebDriverTimeoutException) { return false; }
}

public bool WaitForEnabled()
{
    // ignores NoSuchElement + StaleElementReference
    try { return wait.Until(_ => SearchContext.FindElement(Locator).Enabled); }
    // A Null inner exception implies the element was found but was in a disabled state
    catch (WebDriverTimeoutException ex) when (ex.InnerException is null) { return false; }
}

public bool WaitForDisabled()   // mirror image: !Enabled
```

**This is the most sophisticated code in the library. Three separate insights:**

**(a) `WaitForNotDisplayed` must not ignore `NoSuchElementException`** — because an element that has been
removed from the DOM *is* the success condition. It catches `NoSuchElementException` and returns `true`.
A wrapper with one global ignore-list literally cannot express a negative wait: the exception would be
swallowed by the retry loop and the method would time out waiting for something that already left.

**(b) `when (ex.InnerException is null)` distinguishes "not found" from "found but wrong state".**
Selenium's `WebDriverTimeoutException` carries the last swallowed exception as `InnerException`. If the
inner exception is `null`, no exception ever occurred — the element was found on every poll, and simply
reported `Enabled == false`. So a null inner exception means "found but disabled" → return `false`
cleanly. The comment in the source says exactly that:
`// A Null inner exception implies the element was found but was in a disabled state`.

**(c) `WaitForDisplayed`'s filter `when (ex.InnerException is not StaleElementReferenceException)`
re-throws on persistent staleness.** A timeout because the element never appeared → `false`, an
ordinary assertion failure. A timeout because the element was *continuously* stale for 15 seconds → the
exception propagates, because that's a genuinely broken page, not a "not displayed" answer. The library
distinguishes "answer: no" from "the page is pathological."

> **Interview line:** *"The `when (ex.InnerException is null)` filter in `WaitForEnabled` is the detail
> that convinced me someone thought hard about this. It's the difference between 'the element isn't there'
> and 'the element is there but disabled', which are different test outcomes — and it gets it from
> Selenium's own timeout exception rather than doing an extra round trip."*

### 5.5 `FindElement` / `FindElements` — child scoping

```csharp
public ElementHandler FindElement(By by)
{
    // NOTE: It may not be worth doing the find here.
    // All subsequent actions in this Handler will do this anyway.
    // This may just be adding unnecessary time to this call.  ← author's own comment
    IWait<IWebDriver> wait = ElementWait();
    wait.IgnoreExceptionTypes(typeof(NoSuchElementException));
    IWebElement foundElem = wait.Until(_ => SearchContext.FindElement(Locator));

    ElementHandler newHandler = new(WrappedDriver, by);
    newHandler.SetSearchContext(foundElem);      // child handler scoped to the parent element
    return newHandler;
}
```

Returns a **new handler** scoped to the parent element. Note the eager find of the *parent* — the author
questions it in a comment, since the child's own actions would resolve the context anyway.

**A caveat worth knowing:** the child's `SearchContext` is a resolved `IWebElement`. If the parent
re-renders, the child handler's context goes stale — and while the child's actions ignore
`StaleElementReferenceException`, re-finding against a stale context can't recover. For volatile
containers, prefer a single absolute locator, or re-create the child handler.

---

## 6. The ignored-exception table

Source-exact, from the checked-out source:

| Operation | Ignored (retried) exceptions |
|---|---|
| `Click()` | `NoSuchElement`, `InvalidElementState`, `ElementNotVisible`, `StaleElementReference`, **`ElementClickIntercepted`** |
| `SendKeys(s)` | `NoSuchElement`, `InvalidElementState`, `ElementNotVisible`, `StaleElementReference`, `ElementNotInteractable` |
| `Clear()` | `NoSuchElement`, `InvalidElementState`, `StaleElementReference` |
| `Text()` | `NoSuchElement`, `InvalidElementState`, `ElementNotVisible`, `StaleElementReference` |
| `GetAttribute(n)` | `NoSuchElement`, `InvalidElementState`, `StaleElementReference` |
| `GetWebElement()` | `NoSuchElement`, `StaleElementReference` |
| `WaitForDisplayed()` | `NoSuchElement`, `StaleElementReference` |
| `WaitForNotDisplayed()` | `StaleElementReference` **only** |
| `WaitForEnabled()` / `WaitForDisabled()` | `NoSuchElement`, `StaleElementReference` |
| `FindElement(By)` / `FindElements(By)` | `NoSuchElement` |
| `IgnoreAllWebdriverExceptions(true)` | **+ `WebDriverException`** (the base of nearly everything) |
| `ElementsHandler.ContainsText(s)` | `NoSuchElement` |
| `ElementsHandler.GetSingleWebElement` / `GetAllWebElements` | `NoSuchElement` (via private `GetElements`) |
| `DriverHandler.SwitchToWindow(t)` | `NoSuchWindow` |
| `DriverHandler.SwitchToAlert()` | `NoAlertPresent`, `UnhandledAlert` |
| `DriverHandler.SwitchToIFrame(By[])` | `NoSuchFrame`, `InvalidOperation`, `StaleElementReference`, `NotFound` |
| `DriverHandler.NavigateToPage` / `GetWindowTitle` / `TakeScreenshot` | *none — no wait at all* |

**Why the sets differ, operation by operation:**

- `Click` is the only one retrying **`ElementClickIntercepted`** — the "a sticky header, modal backdrop
  or loading spinner is on top of the button" error. Retrying it for 15 s is precisely the right cure
  and replaces the usual JS-executor click hack or scroll-into-view dance.
- `SendKeys` retries `ElementNotInteractable` (present, visible, but not accepting input — e.g. an input
  that's still `readonly` while Angular initialises) — but not `ElementClickIntercepted`, which can't
  happen for a keystroke.
- `Clear` and `GetAttribute` don't need visibility-related types: `Clear` is a state change and
  `GetAttribute` reads the DOM, neither requiring the element to be interactable.
- `WaitForNotDisplayed` ignores only staleness, because `NoSuchElement` is the answer it wants.
- Navigation, title and screenshot have **no retry** — they're driver-level calls that either work or
  represent a broken session.

> **Interview line:** *"The retry policy is per operation, not global. Fourteen distinct sets. That's
> the difference between a wrapper someone wrote in an afternoon and one that's been through production
> flake — and it's why `WaitForNotDisplayed` can exist at all."*

---

## 7. Return `bool` vs throw

The library uses two failure styles, consistently:

| Style | Methods | On failure |
|---|---|---|
| **Return `bool`** | `WaitForDisplayed`, `WaitForNotDisplayed`, `WaitForEnabled`, `WaitForDisabled`, `ElementsHandler.ContainsText` | catches `WebDriverTimeoutException` → returns `false` |
| **Throw** | `Click`, `SendKeys`, `Clear`, `Text`, `GetAttribute`, `GetWebElement`, `GetElements` | `WebDriverTimeoutException` propagates |

The design intent: **state queries are assertions, actions are actions.** A `WaitFor*` returning `false`
is data you assert on, with your own message:

```csharp
Assert.True(MyAvista.SignIn.SignInButton.WaitForEnabled(),
    "Assert Failed : Sign in button is not enabled.");
```

That reads far better in a report than a bare `WebDriverTimeoutException`, and it's the dominant idiom in
Avista's blocks.

The corollary: **`WaitFor*` results must be asserted.** `element.WaitForDisplayed();` on its own line is
a no-op that silently swallows a real failure. Worth a code-review rule.

`ElementsHandler.GetSingleWebElement` adds a third style — `ArgumentOutOfRangeException` when the
predicate doesn't match exactly one element:

```csharp
if (elems.Count is not 1)
    throw new ArgumentOutOfRangeException(nameof(predicate),
        "The provided predicate did not match exactly one result.");
```

---

## 8. `ElementsHandler`

### 8.1 `ContainsText` — the correct way to wait for text

```csharp
public bool ContainsText(string text)
{
    IWait<IWebDriver> wait = Wait;
    wait.IgnoreExceptionTypes(typeof(NoSuchElementException));
    try
    {
        return wait.Until(_ =>
        {
            IReadOnlyCollection<IWebElement> elems = SearchContext.FindElements(Locator);
            return elems.Any(h => h.Text == text);
        });
    }
    catch (WebDriverTimeoutException) { return false; }
}
```

Polls a *collection* until any member's text matches **exactly** (`==`, not `Contains`). This is the
"wait for the grid to show this value" primitive — and unlike `ElementHandler.Text()`, it genuinely
retries until the content appears.

### 8.2 `GetElementHandlers()` — an index-generating iterator

This is the cleverest method in the library:

```csharp
public IEnumerable<ElementHandler> GetElementHandlers()
{
    int iteration = 1;                     // DOM element indexes are 1-based
    do
    {
        By by;
        if (Locator.Mechanism is "css selector")
            by = By.CssSelector($"{Locator.Criteria}:nth-of-type({iteration})");
        else if (Locator.Mechanism is "xpath")
            by = By.XPath($"{Locator.Criteria}[{iteration}]");
        else
            throw new ArgumentException(
                $"Invalid selector type, {Locator.Mechanism} for method {nameof(GetElementHandlers)}. " +
                "Please convert to any selector type other than Partial Link Text, Link Text, or Tag Name.");

        ElementHandler foundHandler = new(WrappedDriver, by);
        foundHandler.SetSearchContext(SearchContext);
        if (foundHandler.SetTimeout(Timeout).WaitForDisplayed())
        {
            iteration++;
            yield return foundHandler;     // lazy!
        }
        else
        {
            yield break;                   // first miss ends the sequence
        }
    }
    while (true);
}
```

**What it does:** takes your collection locator and *synthesises* an indexed locator per element —
`div.row:nth-of-type(1)`, `:nth-of-type(2)`, … — so every item in the collection is a **full
`ElementHandler` with its own retry semantics**, rather than a raw `IWebElement` that can go stale.

**Why it matters.** With `GetAllWebElements` you get `IList<IWebElement>` — snapshot references that go
stale the instant the list re-renders. With `GetElementHandlers()` each item re-finds itself on every
action. For a grid that re-renders after you click a row, that's the difference between working and
`StaleElementReferenceException`.

**The mechanics to be aware of:**

- It's a **lazy `IEnumerable`** using `yield return`. Nothing happens until you enumerate, and each step
  costs a `WaitForDisplayed()`.
- **Termination is by first miss.** It probes index N; if not displayed, `yield break`. So it works on
  contiguous, homogeneous sibling sets, and would stop early on a gap.
- **Termination costs a full timeout.** After the last real element it probes one index too far and waits
  the whole timeout for something that will never appear. Hence the idiom of shortening the timeout or
  taking a known count:

```csharp
// Avista, ManagePayments.cs — 3s so the terminating probe is cheap
IEnumerable<ElementHandler> items = WalletItemRows.SetTimeoutSeconds(3).GetElementHandlers();

// Avista, BidgelyUsageCharts — bounded, so no terminating probe at all
UsageOnChart = (IList<ElementHandler>)MyAvista.BidgelyUsageChartsPage.UsageCircles
                   .GetElementHandlers().Take(12).ToList();

// Official example — same reasoning, spelled out in a comment
IList<ElementHandler> foundHandlers = _ChallengingDomPage.Headers.GetElementHandlers().Take(7).ToList();
```

- **Only CSS and XPath work.** `Locator.Mechanism` is checked against the literal strings
  `"css selector"` and `"xpath"`; anything else (`By.TagName`, `By.LinkText`, `By.PartialLinkText`,
  `By.Id`, `By.Name`) throws `ArgumentException`. The XML doc also warns `By.Name` is unverified.
- **`:nth-of-type` is not `:nth-child`.** `nth-of-type` counts among siblings **of the same tag name**,
  so mixed-tag containers index differently than you might expect.
- The XML doc adds: *"Please ensure at least two elements can be found when attempting to use this
  method"* — with a single element, `:nth-of-type(1)` semantics can be surprising.

### 8.3 Predicate-based access

```csharp
public IWebElement GetSingleWebElement(Func<IWebElement, bool> predicate)  // exactly 1, else throws
public IList<IWebElement> GetAllWebElements(Func<IWebElement, bool> predicate)

private IList<IWebElement> GetElements(Func<IWebElement, bool> predicate)
{
    IWait<IWebDriver> wait = Wait;
    wait.IgnoreExceptionTypes(typeof(NoSuchElementException));
    return wait.Until(_ =>
    {
        IList<IWebElement> foundElems = SearchContext.FindElements(Locator).Where(predicate).ToList();
        if (foundElems.Any()) return foundElems;
        // Selenium treats this as a failure and will retry this action until:
        //  1. Something is returned
        //  2. The timeout is met and a WebDriverTimeoutException is thrown.
        return null!;
    });
}
```

Returning `null` to mean "keep polling" is the `DefaultWait` idiom, and the comment states it explicitly.
So these methods **wait until at least one element matches the predicate**, then return all matches.

The XML doc on `GetAllWebElements` steers you correctly:

```
/// Prefer to use GetElementHandlers if you need automatic retries on subsequent actions
/// and know there will be more than one result.
```

**Decision rule:**

| Need | Use |
|---|---|
| Wait until some element's text equals X | `ContainsText(x)` |
| Interact with each item, DOM may re-render | `GetElementHandlers()` (+ `Take(n)` or a short timeout) |
| Read-only inspection / counting | `GetAllWebElements(pred)` |
| Exactly one match, want a hard failure otherwise | `GetSingleWebElement(pred)` |

---

## 9. `DriverHandler`

```csharp
public DriverHandler NavigateToPage(Uri uri)      // null-guard, then Navigate().GoToUrl — NO wait
public DriverHandler NavigateToPage(string uri)   // whitespace-guard → delegates to the Uri overload
public string GetWindowTitle()                    // WrappedDriver.Title — NO wait
public ElementHandler  FindElement(By by)         // ← PROPAGATES this handler's timeout + polling
public ElementsHandler FindElements(By by)        // ← same
public DriverHandler SwitchToWindow(string title) // retries, ignores NoSuchWindow
public IAlert SwitchToAlert()                     // retries, ignores NoAlertPresent + UnhandledAlert
public DriverHandler SwitchToIFrame(params By[] bys)  // nested frame PATH in one call
public DriverHandler SetScreenshotLocation(FileInfo location)
public void TakeScreenshot()
```

### `FindElement` propagates configuration

```csharp
public ElementHandler FindElement(By by)
    => new ElementHandler(WrappedDriver, by).SetPollingInterval(PollingInterval).SetTimeout(Timeout);
```

Set the timeout once on the `DriverHandler` and every element you create *through it* inherits it. Note
this is **not** true of `new ElementHandler(driver, by)` in a page object — those get the 15 s/100 ms
defaults. Avista's page objects construct handlers directly, so they use the defaults and tune per call
site.

### `SwitchToWindow` — search by title across all handles

```csharp
public DriverHandler SwitchToWindow(string title)
{
    IWait<IWebDriver> wait = Wait;
    wait.IgnoreExceptionTypes(typeof(NoSuchWindowException));
    wait.Until(w =>
    {
        IReadOnlyCollection<string> handles = w.WindowHandles;
        foreach (var h in handles)
        {
            w.SwitchTo().Window(h);
            if (w.Title == title) return true;
        }
        return false;                    // not found → poll again (a new window may still open)
    });
    return this;
}
```

Handles the "window opens a moment after the click" race for free. **Side effect worth knowing:** on
failure the driver is left focused on whichever window it examined last — it does not restore the
original context.

### `SwitchToIFrame` — a frame *path*

```csharp
public DriverHandler SwitchToIFrame(params By[] bys)
{
    IWait<IWebDriver> wait = Wait;
    wait.IgnoreExceptionTypes(typeof(NoSuchFrameException), typeof(InvalidOperationException),
                              typeof(StaleElementReferenceException), typeof(NotFoundException));
    // Note, some applications will break out of switching to a frame if something on page is still loading.
    foreach (By by in bys)
        wait.Until(f => f.SwitchTo().Frame(f.FindElement(by)));
    return this;
}
```

One call for nested frames, each hop retried:

```csharp
DriverHandler.SwitchToIFrame(
    By.CssSelector("frame[src='/frame_top']"),
    By.CssSelector("frame[src='/frame_left']"));
```

Note it ignores `InvalidOperationException` — Selenium throws that when the frame element exists but
isn't ready to be switched into. There's no `SwitchToDefaultContent()` helper; use
`WrappedDriver.SwitchTo().DefaultContent()`.

### `TakeScreenshot` — the details

```csharp
public void TakeScreenshot()
{
    if (ScreenshotLocation is null)
    {
        ScreenshotLocation = new FileInfo(Path.Combine(Path.GetTempPath(), "screenshots",
            $"{((RemoteWebDriver)WrappedDriver).Capabilities.GetCapability("browserName")}_{DateTime.Now:yyyy.MM.dd_hh.mm.ss}.png"));
    }

    Directory.CreateDirectory(ScreenshotLocation.DirectoryName);
    ScreenshotLocation.Delete();

    if (WrappedDriver is ITakesScreenshot takeScreenshot)
    {
        Screenshot screenshot = takeScreenshot.GetScreenshot();
        Debug.WriteLine($"Saving screenshot to location: {ScreenshotLocation.FullName}");
        screenshot?.SaveAsFile(ScreenshotLocation.FullName, ScreenshotImageFormat.Png);
    }
}
```

- Default path is `%TEMP%/screenshots/{browserName}_{timestamp}.png`.
- **`ScreenshotLocation` is stateful** — `SetScreenshotLocation` sticks for the handler's lifetime.
  Avista sets it per capture: `Driver.SetScreenshotLocation(FinalScreenshot1).TakeScreenshot();`
- It **deletes the target file first**, then creates the directory.
- The `hh` in the format string is **12-hour**, with no AM/PM designator — two screenshots 12 hours apart
  collide. (Avista's own `TakeScreenshot` block sidesteps this with its own `yyyy.MM.d_h.m.s` name.)
- Silent no-op if the driver isn't `ITakesScreenshot`; the XML doc promises *"Will not throw if the path
  does not exist."*

---

## 10. `WebDriverFactory`

```csharp
public IWebDriver GetDriver()
{
    IWebDriver driver;
    switch (BrowserType)
    {
        case BrowserType.Chrome:
            ChromeOptions chromeOptions = new();
            chromeOptions.AddArgument("--disable-extension");
            chromeOptions.AddArgument("--no-sandbox");
            chromeOptions.AddArgument("--disable-infobars");
            chromeOptions.AddUserProfilePreference("credentials_enable_service", false);
            chromeOptions.AddUserProfilePreference("profile.password_manager_enabled", false);
            driver = new ChromeDriver(Directory.GetCurrentDirectory(), chromeOptions);
            break;
        case BrowserType.Firefox:
            FirefoxOptions ffOptions = new();
            ffOptions.AddArgument("-safe-mode");
            driver = new FirefoxDriver(Directory.GetCurrentDirectory(), ffOptions);
            break;
        case BrowserType.Edge:
            EdgeOptions edgeOptions = new() { UnhandledPromptBehavior = UnhandledPromptBehavior.Accept };
            driver = new EdgeDriver(Directory.GetCurrentDirectory(), edgeOptions);
            break;
        case BrowserType.HeadlessChrome:
            // same as Chrome, plus:
            headlessChromeOptions.AddArgument("--headless");
            driver = new ChromeDriver(Directory.GetCurrentDirectory(), headlessChromeOptions);
            break;
        default:
            throw new ArgumentException($"Unknown browser: {BrowserType}");
    }

    driver.Manage().Window.Maximize();                                  // ← always
    driver.Manage().Timeouts().PageLoad = TimeSpan.FromMinutes(2);      // ← always
    return driver;
}
```

**What you inherit whether you asked for it or not:**

| Setting | Effect |
|---|---|
| `Window.Maximize()` | Every session is maximised — responsive-breakpoint tests need explicit resizing afterwards |
| `PageLoad = 2 minutes` | A slow page blocks for up to 2 min before `WebDriverTimeoutException` — much longer than the 15 s element timeout |
| `--no-sandbox` | Required for many CI containers |
| `credentials_enable_service: false`, `profile.password_manager_enabled: false` | Suppresses Chrome's "Save password?" bubble — which would otherwise intercept clicks on login tests |
| `--disable-infobars` | Hides "Chrome is being controlled by automated test software" |
| `--disable-extension` | *(note: the real flag is `--disable-extensions`, plural — this one is likely a typo and a no-op)* |
| `Directory.GetCurrentDirectory()` | The **driver executable** is expected in the test output folder — which is why the csproj references `Selenium.WebDriver.ChromeDriver` |
| Edge: `UnhandledPromptBehavior.Accept` | Auto-accepts unexpected JS dialogs — Edge-only, an inconsistency |

**No `IDisposable`.** The XML doc says: *"Do not forget to dispose of your driver after each test or test
collection."* In Avista that's handled for you — the driver is registered as a singleton in the
TestFramework container and `ServiceProvider.Dispose()` disposes it at the end of the test case
(see [INTELLITECT-TESTFRAMEWORK-INTERNALS.md §10](INTELLITECT-TESTFRAMEWORK-INTERNALS.md#10-lifetimes-and-isolation)).
In the standalone examples it's a `TestBase : IDisposable`.

**No headless Firefox or headless Edge** in the enum — only `HeadlessChrome`. And `BrowserType` is only
consumed by this factory; nothing else in the library knows about browsers.

---

## 11. Version drift: source vs the 3.1.0.6 binary

Both Avista projects reference `IntelliTect.TestTools.Selenate` **3.1.0**, and the built binary in
`Selenium/Avista.Web.IntegrationTests/bin/Debug/net48/` reports assembly version **3.1.0.6**
(`ProductVersion 3.1.0.6+3e5e72e8…`). I compared it against the checked-out source by IL-inspecting the
binary. Three concrete differences:

| | Checked-out source | 3.1.0.6 binary |
|---|---|---|
| `ElementHandler.Click` ignores | `NoSuchElement`, `InvalidElementState`, **`ElementNotVisible`**, `StaleElementReference`, `ElementClickIntercepted` | `NoSuchElement`, `InvalidElementState`, **`ElementNotInteractable`**, `StaleElementReference`, `ElementClickIntercepted` |
| `ElementHandler.SendKeys` ignores | 5 types (both `ElementNotVisible` **and** `ElementNotInteractable`) | 4 types (`ElementNotInteractable` only) |
| `ElementsHandler.GetElementHandlers` | **`GetElementHandlers()`** — no parameters, synthesises indexed locators | **`GetElementHandlers(By by)`** — takes a child locator |

The first two are behaviourally near-equivalent: in Selenium 4,
`ElementNotVisibleException` **derives from** `ElementNotInteractableException`, so ignoring the base
type covers the derived one. The binary's list is the broader (and non-redundant) one.

**The third difference is a real API break, and Avista's code contains calls of both shapes:**

```csharp
// parameterless — matches the SOURCE
Harness/MyAvista/Frontend/UI/Payment/ManagePayments.cs:44
    IEnumerable<ElementHandler> items = WalletItemRows.SetTimeoutSeconds(3).GetElementHandlers();
TestBlocks/MyAvista/ContactUs/UI/VerifyContactUsReasonDropDown.cs:19
    ... ContactUsReasonDropDownList.GetElementHandlers();

// with a By — matches the 3.1.0.6 BINARY
TestBlocks/MyAvista/NexantPortal/FillApplicationPartially.cs:32,42,49
    ... .GetElementHandlers(dropDownOverride)
```

> **Action item, not just trivia:** these two call shapes cannot both compile against a single Selenate
> version. Check what `dotnet restore` actually resolves for each project (`obj/project.assets.json`),
> because one of these call sites is against a version the project isn't using. The parameterless form
> dominates by count (and is the one this document describes in [§8.2](#82-getelementhandlers--an-index-generating-iterator)).

---

## 12. Advantages over raw Selenium / classic POM

| Dimension | Raw Selenium + classic POM | Selenate |
|---|---|---|
| **Element references** | `IWebElement` properties resolve on access and go stale on re-render | Handlers hold `(driver, By)`; re-found on every poll — staleness structurally avoided |
| **Waiting** | A `WebDriverWait` per call site, or `Thread.Sleep` | Built into every operation: 15 s / 100 ms, no opt-in |
| **Retry policy** | One-size-fits-all `ExpectedConditions`, or bespoke helpers | 14 distinct per-operation ignore sets |
| **Click intercepted** | JS-executor click, scroll-into-view, or a sleep | `ElementClickIntercepted` retried for `Click()` only |
| **Negative waits** | Awkward; global ignore-lists swallow the success signal | `WaitForNotDisplayed()` catches `NoSuchElement` → `true` |
| **"Not found" vs "found but disabled"** | Indistinguishable without extra round trips | `when (ex.InnerException is null)` filter separates them |
| **Per-element tuning** | Change a global timeout or add another `WebDriverWait` | `.SetTimeoutSeconds(60)` chained at the call site |
| **Nested frames** | Chained `SwitchTo().Frame(...)`, each needing its own wait | `SwitchToIFrame(by1, by2, …)` — one call, each hop retried |
| **Window by title** | Loop handles yourself, handle the open race | `SwitchToWindow(title)` retries across all handles |
| **Collections** | `IList<IWebElement>` snapshots go stale | `GetElementHandlers()` yields individually-retrying handlers |
| **Shadow DOM** | `GetShadowRoot()` plumbing at each call site | `SetSearchContext(shadowRoot)` once in the page object |
| **Cost of a full page object** | Each property is a round trip when touched | Handlers are inert until used — 1,334 in Avista cost nothing |
| **Escape hatch** | n/a | `WrappedDriver` / `GetWebElement()` — never a cage |
| **Surface to learn** | Large Selenium API + your own helper zoo | 7 types, ~1,000 lines, one template |

**The four arguments to lead with:**

1. **Flake is designed out at the interaction level, not retried at the test level.** The unit of retry
   is one `Click`, with an ignore set chosen for clicking. Avista has **no `Thread.Sleep` in live code**
   and doesn't use whole-test reruns, which would mask real defects.
2. **Lazy locators make staleness a non-event.** The reference is never held across a re-render, so the
   most common Selenium failure mode stops existing for single-shot interactions.
3. **Per-operation retry sets buy expressiveness a global policy can't.** `WaitForNotDisplayed` is the
   proof: it works *because* `NoSuchElement` is deliberately not ignored.
4. **It stays a wrapper, not a framework.** `WrappedDriver` is public, `GetWebElement()` is documented as
   leaving the retry world. Avista uses that to reach Selenium 4's CDP `INetwork` interception and
   `SelectElement` — the wrapper adds retry without taking anything away.

---

## 13. Limitations and escape hatches

| Limitation | Detail | Workaround |
|---|---|---|
| **No `Displayed`/`Enabled`/`Selected` getters** | Only `WaitFor*` variants | `GetWebElement().Selected` (loses retry) |
| **No `Submit`, `Hover`, `DragAndDrop`, `ScrollIntoView`** | Not modelled | `GetWebElement()` + `Actions` (see the official `DragAndDrop` example) |
| **No `SelectElement` support** | Dropdowns unmodelled | `new SelectElement(handler.GetWebElement())` — Avista's `GlobalElements` does this |
| **`Text()` doesn't wait for non-empty text** | `""` is a successful result for `Until` | `ElementsHandler.ContainsText(x)`, or wait on a state first |
| **`GetElementHandlers()` costs a full timeout to terminate** | Probes one index past the end | `.Take(n)` or `.SetTimeoutSeconds(3)` |
| **`GetElementHandlers()` only CSS/XPath** | Throws on `TagName`, `LinkText`, `PartialLinkText`; `By.Name` unverified | Convert the locator |
| **`nth-of-type` semantics** | Counts same-tag siblings, not all children | Use CSS that targets one tag |
| **Child handlers hold a resolved parent** | `FindElement(By)` pins an `IWebElement` as context | Prefer one absolute locator for volatile containers |
| **No `SwitchToDefaultContent()`** | Frame exit unmodelled | `WrappedDriver.SwitchTo().DefaultContent()` |
| **`SwitchToWindow` leaves focus wherever it stopped on failure** | No context restore | Track and restore the handle yourself |
| **`TakeScreenshot` default name uses 12-hour `hh`** | 12-hour collisions | Pass an explicit `FileInfo` |
| **No headless Firefox/Edge** | Only `HeadlessChrome` | Build the driver yourself |
| **`WebDriverFactory` always maximises** | Fights responsive tests | Resize after `GetDriver()` |
| **Timeouts aren't readable** | `Timeout`/`PollingInterval` are `protected` | Track it yourself if you need it |
| **No async API** | Selenium 4 .NET is sync | Playwright, which is why Avista is migrating |
| **`IgnoreAllWebdriverExceptions` is a blunt instrument** | Ignores the base of nearly everything | Documented "as sparingly as possible"; Avista: 0 uses |

**The two escape hatches, and when to take them:**

```csharp
handler.GetWebElement()   // → IWebElement. Act immediately; NEVER cache. Retry is gone.
handler.WrappedDriver     // → IWebDriver. Full Selenium: CDP, INetwork, Actions, JS executor.
```

Avista's `SignIn` block is the canonical example of the second — reaching through `WrappedDriver` to
stub a network request with Selenium 4's CDP support:

```csharp
INetwork network = Driver.WrappedDriver.Manage().Network;
network.AddRequestHandler(new NetworkRequestHandler {
    RequestMatcher   = request => request.Url == "https://wwwmo.myavista.com/account/contactLastUpdated",
    ResponseSupplier = _ => new HttpResponseData { StatusCode = 200, Body = "" }
});
```

---

## 14. Patterns used

| Pattern | Where |
|---|---|
| **Lazy proxy / deferred evaluation** | `ElementHandler` captures `(driver, By)`; resolution deferred to the action. *The* pattern of this library |
| **Decorator / Wrapper** | Handlers wrap `IWebDriver`, adding retry while exposing `WrappedDriver` |
| **Template Method** | `HandlerBase` supplies `Wait`, `Timeout`, `PollingInterval`; subclasses supply operations |
| **Fluent interface + self-type generic** | `protected T SetTimeout<T>(...) where T : HandlerBase => (T)this`, with per-subclass wrappers |
| **Abstract Factory** | `WebDriverFactory(BrowserType).GetDriver()` |
| **Strategy (per operation)** | Each method chooses its own `IgnoreExceptionTypes` set |
| **Strategy (injected)** | `SetSearchContext(ISearchContext)` — document, element, or shadow root |
| **Iterator / lazy sequence** | `GetElementHandlers()` with `yield return` / `yield break` |
| **Specification / predicate** | `GetSingleWebElement(Func<IWebElement,bool>)`, `GetAllWebElements(...)` |
| **Null-as-continue idiom** | Returning `null` inside `Until` to mean "poll again" — used in `GetWebElement` and `GetElements`, with a comment explaining it |
| **Guard clauses** | `ArgumentNullException` on driver/uri; `ArgumentOutOfRangeException` on non-positive timeouts |
| **Exception filters as domain logic** | `when (ex.InnerException is null)` / `when (ex.InnerException is not StaleElementReferenceException)` |
| **Fluent chaining for composition** | `DriverHandler.NavigateToPage(...).FindElement(...).Click()` |

**Principles:** SRP per type (driver vs element vs elements vs factory); a wrapper that never becomes a
cage; per-operation policy over global configuration; and *make the correct thing the only thing* — you
cannot use this API without waiting.

---

## 15. Idiomatic usage, from the official examples

### Standalone (no TestFramework)

```csharp
public class TestBase : IDisposable
{
    public TestBase()
    {
        WebDriver     = new WebDriverFactory(BrowserType.Chrome).GetDriver();
        DriverHandler = new DriverHandler(WebDriver);
    }
    protected IWebDriver WebDriver { get; }
    protected DriverHandler DriverHandler { get; }
    // Dispose(bool) → WebDriver.Dispose()
}
```

### Fluent driver chaining

```csharp
DriverHandler.NavigateToPage("https://the-internet.herokuapp.com/javascript_alerts")
    .FindElement(By.CssSelector("button[onclick='jsConfirm()']"))
    .Click();

DriverHandler.SwitchToAlert().Accept();

Assert.Equal("You clicked: Ok",
    DriverHandler.FindElement(By.CssSelector("p[id='result']")).Text());
```

### Per-call timeout override

```csharp
Assert.True(
    _DynamicLoadingPage.HelloWorldLabel.SetTimeoutSeconds(8).WaitForDisplayed(),
    "Hello World label did not appear when we expected it to.");
```

### Clear + type + verify

```csharp
_DynamicControlsPage.EnableDisableButton.Click();
_DynamicControlsPage.TextBox.SendKeys("Hello!");
Assert.Equal("Hello!", _DynamicControlsPage.TextBox.GetAttribute("value"));
_DynamicControlsPage.TextBox.Clear();
Assert.Equal("", _DynamicControlsPage.TextBox.GetAttribute("value"));
```

### When one wait isn't enough — the escape hatch, used well

The official `ComplexWait` example shows the honest boundary of the library. A TinyMCE cascading menu
needs *"click item, and if the next item doesn't appear, re-click the first"* — a compound condition no
single-element wait can express, so it drops to a raw `WebDriverWait` over two locators:

```csharp
bool OpenMenu(By originalLocator, By secondLocator)
{
    WebDriverWait wait = new(DriverHandler.WrappedDriver, TimeSpan.FromSeconds(5));
    wait.IgnoreExceptionTypes(typeof(NoSuchElementException), typeof(StaleElementReferenceException));
    return wait.Until(x =>
    {
        x.FindElement(originalLocator).Click();
        return x.FindElement(secondLocator).Displayed;    // retry BOTH together
    });
}
```

Note it uses `handler.Locator` to feed the raw wait — the handlers remain the single source of truth for
selectors even when the waiting is hand-rolled. **That's the pattern to imitate: escape the wrapper for
control flow, never for locator duplication.**

---

## 16. Diagrams

### One operation, end to end

```
   page object property (inert)
   public ElementHandler SubmitButton => new ElementHandler(_Driver, By.CssSelector("button[ng-click='login()']"));
                │
                │  .Click()
                ▼
   ┌──────────────────────────────────────────────────────────────┐
   │ ElementWait()                                                │
   │   Wait  → NEW DefaultWait<IWebDriver> { 15s, 100ms }         │
   │   if (_IgnoreExceptions) += WebDriverException               │
   └───────────────────────────┬──────────────────────────────────┘
                               ▼
   ┌──────────────────────────────────────────────────────────────┐
   │ IgnoreExceptionTypes(                                        │
   │     NoSuchElement, InvalidElementState, ElementNotVisible,   │
   │     StaleElementReference, ElementClickIntercepted)          │
   └───────────────────────────┬──────────────────────────────────┘
                               ▼
   ┌──────────────────────────────────────────────────────────────┐
   │ wait.Until(_ => {                                            │
   │     SearchContext.FindElement(Locator).Click();  ← RE-FIND    │
   │     return true;                                             │
   │ })                                                           │
   │                                                              │
   │   t=0ms     find → NoSuchElement          → swallow, retry   │
   │   t=100ms   find → ElementClickIntercepted → swallow, retry   │
   │   t=200ms   find → StaleElementReference   → swallow, retry   │
   │   t=300ms   find → Click() OK              → return true ✔    │
   │   …                                                          │
   │   t=15000ms → WebDriverTimeoutException                      │
   │               (InnerException = last swallowed exception)     │
   └──────────────────────────────────────────────────────────────┘
```

### Where a test's time goes

```
   Timeout    15 s  ─────────────────────────────────────────────┐  give up here
   Poll      100 ms ─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─… ~150 attempts
                     │ │ │
                     │ │ └── each attempt = ONE FindElement + ONE action
                     │ └──── swallowed exception → next attempt
                     └────── success → return immediately (fast path)

   PageLoad     2 min  ← set by WebDriverFactory; a slow navigation blocks far
                          longer than any element wait. Different budget entirely.
```

### The type hierarchy and what each layer adds

```
   HandlerBase                    + WrappedDriver, Timeout(15s), PollingInterval(100ms), Wait factory
   │                              + SetTimeout<T> / SetPollingInterval<T>  (self-type fluent)
   │
   ├── DriverHandler              + navigate, window/frame/alert switching, screenshots
   │                             + FindElement(By)/FindElements(By) that PROPAGATE timeout+polling
   │
   └── ElementBase                + Locator (By), SearchContext (driver | element | shadow root)
       │
       ├── ElementHandler         + Click/SendKeys/Clear/Text/GetAttribute
       │                         + WaitForDisplayed/NotDisplayed/Enabled/Disabled
       │                         + GetWebElement()  ← exits the retry world
       │                         + IgnoreAllWebdriverExceptions
       │
       └── ElementsHandler        + ContainsText
                                 + GetElementHandlers()   ← lazy, index-synthesising, retrying
                                 + GetSingleWebElement / GetAllWebElements (predicates)
```

---

## 17. Interview Q&A

**Q1. What problem does Selenate solve?**
The two dominant Selenium failure modes: stale element references and missing waits. Classic page objects
expose `IWebElement` properties that resolve on access and hold a reference that a re-render invalidates,
so teams paper over it with `Thread.Sleep` and bespoke retry helpers. Selenate replaces the element with
a *handler* that stores only the driver, the `By`, a timeout and a polling interval, and re-finds the
element inside a `DefaultWait` on every single action.

**Q2. How does it eliminate `StaleElementReferenceException`?**
By never holding a reference across a re-render. `Click()` calls
`SearchContext.FindElement(Locator).Click()` *inside* `wait.Until`, so if the DOM changes the poll simply
fails, `StaleElementReferenceException` is in the ignore list, and the next poll 100 ms later re-finds
the element. The reference lives for microseconds. It can still bite you if you cache
`GetWebElement()` — which the XML doc explicitly warns about.

**Q3. What are the defaults, and where do they come from?**
`HandlerBase` initialises `Timeout = TimeSpan.FromSeconds(15)` and
`PollingInterval = TimeSpan.FromMilliseconds(100)` — about 150 attempts per operation. Separately,
`WebDriverFactory` sets `Timeouts().PageLoad = 2 minutes` and maximises the window on every driver it
creates. Element waits and page-load waits are different budgets.

**Q4. Why is `Wait` a property rather than a field?**
Because `IgnoreExceptionTypes` mutates the wait. `protected DefaultWait<IWebDriver> Wait => new(...)` is
expression-bodied, so every access constructs a fresh one. If it were cached, `Click()`'s ignore list
would leak into `Text()` and every operation would gradually inherit every other operation's retry
policy.

**Q5. Why per-operation ignored exceptions instead of one global list?**
Because the correct retry set depends on the operation. `Click()` is the only one retrying
`ElementClickIntercepted` — the overlay/spinner case — while `SendKeys` retries
`ElementNotInteractable` instead. Most importantly `WaitForNotDisplayed()` ignores **only**
`StaleElementReferenceException`: it *catches* `NoSuchElementException` and returns `true`, because an
element that left the DOM is the success condition. A global ignore-list makes negative waits
inexpressible — the retry loop would swallow the very signal you're waiting for.

**Q6. How does `WaitForEnabled` distinguish "not found" from "found but disabled"?**
Via an exception filter: `catch (WebDriverTimeoutException ex) when (ex.InnerException is null)`.
Selenium attaches the last swallowed exception to the timeout. A `null` inner exception means no
exception ever occurred — the element was found on every poll and simply reported `Enabled == false`. So
null inner → "found but disabled" → return `false` cleanly. A non-null inner (e.g. persistent
`NoSuchElement`) propagates. The source has a comment saying exactly that. It's the detail that shows
someone thought hard about this.

**Q7. Why do some methods return `bool` and others throw?**
State queries are assertions; actions are actions. `WaitForDisplayed`/`WaitForEnabled`/`ContainsText`
catch `WebDriverTimeoutException` and return `false`, so you assert with your own message:
`Assert.True(x.WaitForEnabled(), "Assert Failed : Sign in button is not enabled.")` reads far better in a
report than a raw timeout. Actions — `Click`, `SendKeys`, `Text` — let the timeout propagate, because
there's no meaningful "false" for them. The corollary is a code-review rule: **a bare
`element.WaitForDisplayed();` with no assertion is a silent no-op.**

**Q8. Explain `GetElementHandlers()`.**
It's a lazy iterator that synthesises an indexed locator per element — `:nth-of-type(n)` for CSS,
`[n]` for XPath — so every item in a collection is a full `ElementHandler` with its own retry semantics,
rather than a snapshot `IWebElement` that goes stale when the list re-renders. It probes each index with
`WaitForDisplayed()` and `yield break`s on the first miss. Two practical consequences: termination costs
a full timeout because it probes one index past the end — hence the idiom of `.Take(12)` or
`.SetTimeoutSeconds(3)` — and it only supports CSS and XPath, throwing `ArgumentException` for
`TagName`/`LinkText`/`PartialLinkText`.

**Q9. When would you use `GetAllWebElements` instead?**
Read-only inspection or counting, where you don't act on the elements afterwards — e.g.
`Headers.GetAllWebElements(x => x.Displayed).Count`. The XML doc steers you: *"Prefer to use
`GetElementHandlers` if you need automatic retries on subsequent actions."* Note both paths go through a
private `GetElements` that returns `null` inside `Until` to mean "keep polling", so they wait until at
least one element matches the predicate.

**Q10. How does the fluent API type-check across the hierarchy?**
A self-type generic on the base: `protected T SetTimeout<T>(TimeSpan) where T : HandlerBase` returning
`(T)this`, plus a thin public wrapper in each subclass that pins `T` — `ElementHandler SetTimeout(...)
=> SetTimeout<ElementHandler>(...)`. That's how `.SetTimeoutSeconds(60).WaitForEnabled()` compiles: the
setter returns `ElementHandler`, not `HandlerBase`. Covariant return types weren't available in
`netstandard2.0`/C# 8, so this is the workaround.

**Q11. How do you handle shadow DOM?**
`ElementBase.SearchContext` is an `ISearchContext`, defaulting to the driver but settable via
`SetSearchContext`. Since `ShadowRoot` implements `ISearchContext`, the official example does:
```csharp
public ISearchContext ShadowRootContext => ShadowRootElement.GetWebElement().GetShadowRoot();
public ElementHandler OriginalText =>
    new ElementHandler(Driver, By.CssSelector("slot[name='my-text']")).SetSearchContext(ShadowRootContext);
```
One hook covers shadow DOM, element scoping, and iframe-free component isolation.

**Q12. What do you do when the wrapper can't express what you need?**
Two escape hatches, both deliberate. `GetWebElement()` returns a raw `IWebElement` — the XML doc says
subsequent actions won't retry — for `SelectElement`, `Actions`, `GetShadowRoot()`. And `WrappedDriver`
is a public `IWebDriver` for anything driver-level; Avista uses it for Selenium 4's CDP `INetwork`
request interception to stub an endpoint during sign-in. The official `ComplexWait` example is the model:
drop to a raw `WebDriverWait` for compound conditions, but keep using `handler.Locator` so selectors are
never duplicated.

**Q13. What does `WebDriverFactory` decide for you?**
More than you'd expect: `Window.Maximize()` and `PageLoad = 2 minutes` on every driver; for Chrome,
`--no-sandbox`, `--disable-infobars`, and two profile preferences that disable the password manager —
which matters because Chrome's "Save password?" bubble would otherwise intercept clicks on login tests.
It also expects the driver executable in `Directory.GetCurrentDirectory()`, which is why the test project
references `Selenium.WebDriver.ChromeDriver`. It is **not** `IDisposable`; the doc tells you to dispose
the driver yourself. There's a likely typo too — `--disable-extension` should be `--disable-extensions`,
so that flag is probably a no-op.

**Q14. Who disposes the driver in Avista's setup?**
The TestFramework container. `IWebDriver` is registered as a singleton via a factory delegate, so
`ServiceProvider.Dispose()` at the end of `TestCase.Execute()` disposes it — after the finally blocks
have run, so teardown can still use the browser. In the standalone Selenate examples it's a
`TestBase : IDisposable` instead.

**Q15. Any performance cost to declaring hundreds of handlers?**
Essentially none. A handler is four fields and touches the browser zero times until you act — Avista
declares 1,334 `ElementHandler` properties across 83 page objects. The real costs are the polling
round-trips and, specifically, `GetElementHandlers()`' terminating probe, which burns a full timeout
finding nothing. That's the one place to be deliberate.

**Q16. Biggest limitations?**
No direct `Displayed`/`Enabled`/`Selected` getters — only `WaitFor*`. No `Hover`, `Submit`,
`ScrollIntoView`, `DragAndDrop`, or dropdown support, so `Actions` and `SelectElement` need
`GetWebElement()`. `Text()` doesn't wait for *non-empty* text, because `""` is a successful result for
`Until`. No `SwitchToDefaultContent()`. `SwitchToWindow` leaves focus wherever it stopped on failure. No
headless Firefox or Edge. Timeouts are `protected`, so you can't read one back. And no async API at all,
which is the structural reason Avista is migrating the UI layer to Playwright.

**Q17. How does Selenate compare to Playwright's auto-waiting?**
They target the same problem, and Playwright wins on mechanism. Selenate polls from *outside* the browser
— find, act, catch, sleep 100 ms, repeat — whereas Playwright's actionability checks run in-process and
it retries assertions natively via `Assertions.Expect(...)`. Playwright also gives semantic,
accessibility-first locators (`GetByRole`, `GetByLabel`) instead of brittle CSS/XPath, plus tracing with
DOM snapshots. Selenate is the right answer if you're committed to Selenium; Avista set
`Assertions.SetDefaultExpectTimeout(15000)` to match Selenate's 15 s so both stacks behave the same
during the migration.

**Q18. If you owned Selenate, what would you change first?**
Expose `Timeout`/`PollingInterval` as public getters so a test can report what it waited for. Add
`Displayed`/`Enabled`/`Selected` value getters that keep retry semantics, so `GetWebElement()` stops
being the default answer. Give `GetElementHandlers()` an explicit count or a "stop probing" option to
kill the terminating-timeout cost. Add `SwitchToDefaultContent()` and restore window focus on
`SwitchToWindow` failure. Fix the `--disable-extension` typo and the 12-hour `hh` in the default
screenshot filename. And resolve the `GetElementHandlers` overload split — Avista's code currently
contains calls matching two different versions of that method.

---

## 18. Cheat sheet

```csharp
// ── construction ─────────────────────────────────────────────────────────────
IWebDriver driver = new WebDriverFactory(BrowserType.Chrome).GetDriver();
//                  Chrome | HeadlessChrome | Firefox | Edge
//                  always: Maximize() + PageLoad = 2 min
var d   = new DriverHandler(driver);
var el  = new ElementHandler(driver, By.Id("x"));
var els = new ElementsHandler(driver, By.CssSelector(".row"));
// DEFAULTS: Timeout 15s, PollingInterval 100ms

// ── per-call configuration (all chainable, all return the concrete type) ─────
el.SetLocator(By.Id("y"))
  .SetTimeout(TimeSpan.FromSeconds(30)).SetTimeoutSeconds(30)
  .SetPollingInterval(TimeSpan.FromMilliseconds(250)).SetPollingIntervalMilliseconds(250)
  .SetSearchContext(parentElementOrShadowRoot)
  .IgnoreAllWebdriverExceptions(true);        // blunt; use sparingly (Avista: 0 uses)

// ── driver level ─────────────────────────────────────────────────────────────
d.NavigateToPage(new Uri(url));  d.NavigateToPage(url);       // no retry
d.GetWindowTitle();                                            // no retry
d.FindElement(By…);  d.FindElements(By…);                     // inherit d's timeout + polling
d.SwitchToWindow("Title");                                     // retries; leaves focus on failure
d.SwitchToAlert().Accept();                                    // retries
d.SwitchToIFrame(By.Id("outer"), By.Id("inner"));              // nested path, each hop retried
d.SetScreenshotLocation(new FileInfo(path)).TakeScreenshot();  // sticky location; deletes target first
d.WrappedDriver;                                               // full Selenium escape hatch

// ── element actions (throw on timeout) ───────────────────────────────────────
el.Click();                    // + ElementClickIntercepted
el.SendKeys("text");           // + ElementNotInteractable
el.Clear();
string t = el.Text();          // does NOT wait for non-empty!
string v = el.GetAttribute("value");
IWebElement raw = el.GetWebElement();   // waits for Displayed; NO retry afterwards; never cache

// ── element state (return bool — ALWAYS assert the result) ───────────────────
Assert.True(el.WaitForDisplayed(),    "…");
Assert.True(el.WaitForNotDisplayed(), "…");   // NoSuchElement ⇒ true
Assert.True(el.WaitForEnabled(),      "…");   // null inner ⇒ found but disabled
Assert.True(el.WaitForDisabled(),     "…");

// ── child scoping ────────────────────────────────────────────────────────────
ElementHandler child  = el.FindElement(By.CssSelector("span"));     // context = resolved parent
ElementsHandler kids  = el.FindElements(By.CssSelector("li"));

// ── collections ──────────────────────────────────────────────────────────────
els.ContainsText("exact text");                                  // waits; == not Contains
foreach (var h in els.SetTimeoutSeconds(3).GetElementHandlers())  // lazy, retrying, CSS/XPath only
    Assert.True(h.WaitForDisplayed());
var twelve = els.GetElementHandlers().Take(12).ToList();          // bounded → no terminating probe
IWebElement one  = els.GetSingleWebElement(e => e.Text == "x");  // throws unless exactly 1
IList<IWebElement> all = els.GetAllWebElements(e => e.Displayed); // read-only use
```

### Retry sets, condensed

| Op | Extra beyond `NoSuchElement` + `StaleElementReference` |
|---|---|
| `Click` | `InvalidElementState`, `ElementNotVisible`, **`ElementClickIntercepted`** |
| `SendKeys` | `InvalidElementState`, `ElementNotVisible`, `ElementNotInteractable` |
| `Text` | `InvalidElementState`, `ElementNotVisible` |
| `Clear`, `GetAttribute` | `InvalidElementState` |
| `GetWebElement`, `WaitForDisplayed/Enabled/Disabled` | — |
| `WaitForNotDisplayed` | **`StaleElementReference` only** (`NoSuchElement` ⇒ success) |
| `FindElement(s)`, `ContainsText`, `GetElements` | `NoSuchElement` only |

### Golden rules

1. Never cache a `GetWebElement()` result.
2. Always assert a `WaitFor*` return value.
3. Never `Thread.Sleep` — tune the timeout at the call site instead.
4. `Text()` doesn't wait for content; use `ContainsText` when you need the value to appear.
5. Bound `GetElementHandlers()` with `Take(n)` or a short timeout.
6. Escape to `WrappedDriver` for control flow, never for locators.
