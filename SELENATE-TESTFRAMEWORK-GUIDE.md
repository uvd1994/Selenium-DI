# Avista UI/API Automation — Selenate + IntelliTect TestFramework
### The complete internals, patterns & interview reference

> **Scope of this document.** Everything below is derived from *this* repository:
> `AvistaCode/Selenium/Avista.Web.IntegrationTests` (Selenium-only, older) and
> `AvistaCode/PWR/Avista.Web-2.IntegrationTests` (Selenium **+** Playwright, newer),
> plus the two IntelliTect libraries they consume.
>
> **The library source is now in the repo** at `AvistaCode/Intellitect Selenate/` and
> `AvistaCode/Intellitect Test Framework/`, and every internals claim below has been **re-verified
> against that source**. Deep dives live in two companion documents — read those when you want the
> line-by-line detail:
>
> | Document | Covers |
> |---|---|
> | [INTELLITECT-TESTFRAMEWORK-INTERNALS.md](INTELLITECT-TESTFRAMEWORK-INTERNALS.md) | The test engine: `TestBuilder`, `Build()` validation, `TestCase.Execute()`, the resolution funnel, throw matrix, lifetimes, error catalogue, design critique, 25 Q&As |
> | [INTELLITECT-SELENATE-INTERNALS.md](INTELLITECT-SELENATE-INTERNALS.md) | The browser layer: `HandlerBase` waits, every `ElementHandler` method and its exact retry set, `GetElementHandlers()`, `DriverHandler`, `WebDriverFactory`, 18 Q&As |
>
> This document remains the **integration view**: how Avista's 722 tests, 890 blocks and 83 page objects
> sit on top of those two libraries.

---

## Table of contents

1. [The 60-second version (say this in an interview)](#1-the-60-second-version)
2. [Repository map](#2-repository-map)
3. [The architecture in one diagram](#3-the-architecture-in-one-diagram)
4. [Library 1 — IntelliTect.TestTools.TestFramework internals](#4-library-1--intellitecttesttoolstestframework-internals)
5. [Library 2 — IntelliTect.TestTools.Selenate internals](#5-library-2--intellitecttesttoolsselenate-internals)
6. [How a test actually runs (end-to-end trace)](#6-how-a-test-actually-runs-end-to-end-trace)
7. [Test format — anatomy, templates, conventions](#7-test-format--anatomy-templates-conventions)
8. [Test blocks — the four flavours](#8-test-blocks--the-four-flavours)
9. [The harness layer (page objects, controllers, queries)](#9-the-harness-layer)
10. [Dependency injection: what is registered and how it resolves](#10-dependency-injection-what-is-registered-and-how-it-resolves)
11. [Configuration & environments](#11-configuration--environments)
12. [Test data strategy — TurboQuery](#12-test-data-strategy--turboquery)
13. [Logging, screenshots, traces, Azure DevOps](#13-logging-screenshots-traces-azure-devops)
14. [Design patterns used — with the file that proves each](#14-design-patterns-used)
15. [Concepts glossary](#15-concepts-glossary)
16. [Advantages over a traditional Selenium setup](#16-advantages-over-a-traditional-selenium-setup)
17. [Honest trade-offs and weaknesses](#17-honest-trade-offs-and-weaknesses)
18. [The Playwright migration (dual-stack state)](#18-the-playwright-migration)
19. [Recipe: add a new test from scratch](#19-recipe-add-a-new-test-from-scratch)
20. [Gotchas that bite people](#20-gotchas-that-bite-people)
21. [Cheat sheets](#21-cheat-sheets)
22. [Interview Q&A](#22-interview-qa)
23. [Appendix — how the internals were verified](#23-appendix--how-the-internals-were-verified)

---

## 1. The 60-second version

> "It's a **composable, DI-driven integration test framework** for Avista's MyAvista customer portal —
> ~720 xUnit tests across UI, REST API and Oracle/SQL database layers.
>
> Instead of writing procedural test methods, a test is **declared** as a pipeline: you use a fluent
> `TestBuilder` to register dependencies and then chain small, single-purpose classes called **test blocks**.
> The framework resolves each block from a `Microsoft.Extensions.DependencyInjection` container, injects
> what it needs, runs it, and **pipes each block's return value into the next block by type**.
> That gives us ~890 reusable blocks that compose into 720 tests — the same `SignIn` block is used by
> hundreds of tests, written once.
>
> For the browser we use **Selenate**, a thin wrapper over Selenium WebDriver that replaces raw
> `IWebElement` with lazy, self-retrying **handlers**. Every action (`Click`, `SendKeys`, `Text`) is wrapped
> in a `DefaultWait` with a per-operation set of ignored exceptions, so stale elements, not-yet-interactable
> elements and click-intercepted errors retry automatically for 15 seconds instead of failing the test.
> That kills the two biggest sources of Selenium flake: hard `Thread.Sleep` and `StaleElementReferenceException`.
>
> Teardown is declarative too — `AddFinallyBlock<T>()` blocks always run, even when the test fails,
> and their exceptions are aggregated with the test failure rather than hiding it.
>
> We're mid-migration to **Playwright** for the UI layer; the framework itself didn't change, we just added
> `PlaywrightTestBlock` alongside `SeleniumTestBlock` and both run in the same pipeline."

**Hard numbers (PWR project):** 722 `[Fact]` tests · 98 test classes · 890 test-block files ·
83 page-object files · 227 harness files · 1,334 `ElementHandler` declarations · 176 Playwright `ILocator` declarations.

---

## 2. Repository map

```
AvistaCode/
├── Selenium/Avista.Web.IntegrationTests/     ← OLDER: Selenium-only
│   │                                           TestFramework 2.0.0-beta-8, LangVersion 8
│   ├── Pages/          (28 files, 0 live lines — 100% commented out)  ← DEAD legacy POM
│   ├── Components/     (11 files, 0 live lines — 100% commented out)  ← DEAD legacy POM
│   ├── Harness/        live page objects using Selenate ElementHandler
│   ├── TestBlocks/     894 files
│   └── Tests/          729 [Fact]
│
├── PWR/Avista.Web-2.IntegrationTests/        ← NEWER: Selenium + Playwright
│   │                                           TestFramework 2.1.0, LangVersion 12
│   ├── AppInfo/        typed config POCOs + per-env JSON
│   ├── Harness/        page objects (Selenate + Playwright), REST controllers, DB queries
│   ├── TestBlocks/     890 files — the reusable steps
│   ├── Tests/          722 [Fact] — the pipelines
│   └── Utilities/      loggers, CSV, screenshots, TestBuilder extensions
│
├── AutomatedTestUtilities/New folder/        ← shared internal NuGet packages (source)
│   ├── QueryUtilities/              → Query, TurboQuery, QueryUtilitiesFixture, Oracle/MsSql
│   ├── MyAvistaMembershipUtilities/ → Membership, ManageWallet, ManageOutages
│   └── AzureDevopsUtilities/        → test-result & attachment upload
│
├── Intellitect Selenate/TestTools.Selenate/            ← LIBRARY SOURCE (3.x line, 1,019 lines)
│   ├── IntelliTect.TestTools.Selenate/                   7 types — see the Selenate deep dive
│   ├── IntelliTect.TestTools.Selenate.Tests/             unit tests
│   └── Examples/                                         official usage examples
│
└── Intellitect Test Framework/TestTools.TestFramework/  ← LIBRARY SOURCE (2.0.x line, 911 lines)
    ├── IntelliTect.TestTools.TestFramework/              8 types — see the TestFramework deep dive
    ├── IntelliTect.TestTools.TestFramework.Tests/        the behavioural spec, incl. ErrorMessages.cs
    └── ExampleTests/                                     official example (stale — see below)
```

> **Version reality check.** The checked-out `TestFramework` source is the **pre-async 2.0.x** line: no
> `AddAsyncTestBlock`, no `AddAsyncFinallyBlock`, no `ExecuteTestCase()`. The `Selenium` project pins
> **2.0.0-beta-8**; the `PWR` project moved to **2.1.0** precisely to get the async block methods, because
> the 2.0 engine invokes `Execute` reflectively and never awaits a returned `Task`. The checked-out
> `Selenate` source is on the 3.x line and differs from the shipped 3.1.0.6 binary in three specific
> places — see [INTELLITECT-SELENATE-INTERNALS.md §11](INTELLITECT-SELENATE-INTERNALS.md#11-version-drift-source-vs-the-3106-binary),
> which flags a real action item about `GetElementHandlers`.

**The single most important thing to notice:** `Selenium/.../Pages/*.cs` and `Components/*.cs` contain
**zero lines of live code** — every line is commented out. That is the *traditional* Selenium POM this
framework replaced (a `Browser` wrapper + `BasePage` exposing `IWebElement` properties + `WebDriverWait`
per page). It's still in the tree as a fossil. Section 16 uses it as the before/after.

---

## 3. The architecture in one diagram

```mermaid
graph TD
    subgraph runner["xUnit runner / VSTest / Azure DevOps"]
        XU["xUnit test discovery<br/>[Fact] + [Collection]"]
    end

    subgraph testlayer["TEST LAYER — Tests/*.cs  (declares WHAT)"]
        BT["BaseTest<br/>ITestOutputHelper · QueryUtilitiesFixture<br/>AppInfoSettingsFactory · SelenateFactory"]
        TM["Test method [Fact]<br/>builds a TestBuilder pipeline"]
    end

    subgraph fw["FRAMEWORK — IntelliTect.TestTools.TestFramework"]
        TB["TestBuilder (fluent)<br/>AddDependency* / AddTestBlock / AddFinallyBlock / AddLogger"]
        VAL["Build() → dependency-graph validation<br/>ValidationExceptions"]
        TC["TestCase.Execute()<br/>owns the DI scope + BlockOutput dictionary"]
        BLK["Block metadata<br/>Type · ExecuteMethod · ExecuteParams<br/>PropertyParams · ExecuteArgumentOverrides"]
    end

    subgraph di["Microsoft.Extensions.DependencyInjection"]
        SP["ServiceProvider → IServiceScope<br/>one scope per test case"]
    end

    subgraph blocks["BLOCK LAYER — TestBlocks/*.cs  (the HOW, ~890 reusable steps)"]
        TBB["TestBlock : ITestBlock<br/>Log · MultiTargetLog"]
        STB["SeleniumTestBlock<br/>MyAvistaHarness · DriverHandler"]
        PTB["PlaywrightTestBlock<br/>Harness · IPage · Expect()"]
    end

    subgraph harness["HARNESS LAYER — Harness/**  (knows the app)"]
        PO["Page objects<br/>ElementHandler / ILocator properties"]
        CTRL["REST controllers<br/>WebService + RestSharp"]
        QRY["DB queries<br/>Oracle / MsSql"]
        SVC["IWS / BUS / Gateway services"]
    end

    subgraph sel["Selenate (Selenium wrapper)"]
        WDF["WebDriverFactory(BrowserType)"]
        DH["DriverHandler : HandlerBase"]
        EH["ElementHandler / ElementsHandler : ElementBase"]
        HB["HandlerBase<br/>DefaultWait · 15s timeout · 100ms poll"]
    end

    subgraph pw["Playwright"]
        PF["PlaywrightFactory<br/>Playwright→Browser→Context→IPage + Tracing"]
        LOC["ILocator · Assertions.Expect"]
    end

    subgraph sut["SYSTEM UNDER TEST"]
        APP["MyAvista web app (Sitecore/Angular)"]
        API["Gateway API · MuleSoft · BUS · IWS"]
        DB["Oracle CCB / MDM · MSSQL Sitecore"]
        TQ["TurboQuery (test-data selection service)"]
    end

    subgraph obs["OBSERVABILITY"]
        LOGX["LogToXUnit → ITestOutputHelper"]
        LOGC["MultiTargetLogger → NLog CSV + supplemental logs"]
        SS["ScreenshotUtilities → PNG"]
        TR["Playwright trace .zip"]
        ADO["AzureDevopsUtilities → test-result attachments"]
    end

    XU --> BT --> TM --> TB --> VAL --> TC
    TC --> SP
    TC --> BLK
    SP -.injects.-> TBB
    TBB --> STB
    TBB --> PTB
    TC ==>|"runs in order,<br/>pipes outputs by type"| STB
    TC ==> PTB
    STB --> PO
    STB --> CTRL
    STB --> QRY
    PTB --> PO
    TBB --> QRY
    TBB --> SVC
    PO --> EH --> HB
    PO --> DH --> HB
    PO --> LOC
    WDF -.creates IWebDriver.-> SP
    PF -.creates IPage.-> SP
    HB --> APP
    LOC --> APP
    CTRL --> API
    SVC --> API
    QRY --> DB
    QRY --> TQ
    TC --> LOGX
    TC --> LOGC
    STB --> SS
    PTB --> TR
    SS --> ADO
    LOGC --> ADO
```

### Same thing in ASCII (for terminals / whiteboard)

```
  ┌─────────────────────────────────────────────────────────────────────────────┐
  │ xUnit runner  →  [Collection("Data Collection")]  →  QueryUtilitiesFixture  │
  │                                                      (shared HTTP clients)  │
  └──────────────────────────────┬──────────────────────────────────────────────┘
                                 v
  TEST          class XxxTests : BaseTest              "WHAT should happen"
  (declarative)   [Fact] void MyTest() {
                    new TestBuilder()
                      .AddCSVLogger()                  ── logger
                      .AddTestCaseId(471315)           ── AzDO traceability
                      .AddDependencyService<AppInfoSettings>(factory)   ┐
                      .AddTurboQueryDependencies(Fixture, query)        │ REGISTER
                      .AddMyAvistaHarness()                             │ (DI)
                      .AddMembershipDependencies(Fixture, AppInfoFactory)┘
                      .AddTestBlock<GetAccountFromTurboQuery>()   ┐
                      .AddTestBlock<PopulateAccount>()            │ ORDER
                      .AddTestBlock<CreateMembership>()           │ (pipeline)
                      .AddTestBlock<NavigateToSignIn>()           │
                      .AddTestBlock<SignIn>()                     │
                      .AddTestBlock<VerifyUiElements>()           ┘
                      .AddFinallyBlock<DeleteMembership>()        ── always runs
                      .Build().Execute();
                  }
                                 │
                                 v
  FRAMEWORK   TestBuilder.Build() ── validates the whole dependency graph FIRST
              TestCase.Execute()  ── BuildServiceProvider → CreateScope (1 per test)
                                 │
                    ┌────────────┴─────────────────────────────────┐
                    │ for each block:                              │
                    │   TryGetBlock            (resolve/activate)  │
                    │   TrySetBlockProperties  (property inject)   │
                    │   TryGetExecuteArguments (args by TYPE)      │
                    │   TryRunBlock            (invoke + capture)  │
                    │        └─ BlockOutput[returnType] = result ──┼── feeds next block
                    │   on failure → stop, record TestBlockException│
                    └────────────┬─────────────────────────────────┘
                                 │  then ALWAYS: finally blocks (same 4 steps)
                                 v
  BLOCK       TestBlock  ├─ SeleniumTestBlock  { MyAvistaHarness MyAvista; DriverHandler Driver; }
  (reusable)             └─ PlaywrightTestBlock { Harness MyAvista; IPage Page; Expect(); }
                                 │
                                 v
  HARNESS     Page objects ── ElementHandler(driver, By...)  |  ILocator (Playwright)
              Controllers  ── RestSharp → /account/login etc.
              Queries      ── Oracle CCB / MSSQL Sitecore
                                 │
                                 v
  SELENATE    ElementHandler.Click()
                └─ ElementWait().IgnoreExceptionTypes(NoSuchElement, InvalidElementState,
                     ElementNotInteractable, StaleElementReference, ElementClickIntercepted)
                     .Until(d => { el.Click(); return true; })     ← retry loop, 15s / 100ms
                                 │
                                 v
  SUT         MyAvista web app · Gateway/MuleSoft/BUS APIs · Oracle CCB · TurboQuery
```

**The one-line mental model:**
`Test = declarative pipeline` → `Framework = DI + reflection engine` → `Blocks = reusable steps` →
`Harness = knows the app` → `Selenate/Playwright = knows the browser`.
Each layer only talks to the one below it.

---

## 4. Library 1 — IntelliTect.TestTools.TestFramework internals

> Summary view. For the line-by-line walkthrough — `Build()`, `Execute()`, the resolution funnel, the
> throw matrix, the full error catalogue and a design critique — see
> [INTELLITECT-TESTFRAMEWORK-INTERNALS.md](INTELLITECT-TESTFRAMEWORK-INTERNALS.md).

### 4.1 The whole library is 911 lines

```
TestBuilder.cs        327   registration + validation
TestCase.cs           432   the execution engine
DebugLogger.cs         68   default logger (writes to Debug.WriteLine)
TestCaseException.cs   36
Block.cs               23   internal reflection cache
ITestCaseLogger.cs     13
ITestBlock.cs           6
TestBlock.cs            6
                    ─────
                      911   netstandard2.0 · LangVersion 11 · Nullable enable
```

```
namespace IntelliTect.TestTools.TestFramework

interface ITestBlock            { ITestCaseLogger? Log { get; } }        // getter ONLY
class     TestBlock : ITestBlock{ ITestCaseLogger? Log { get; set; } }   // adds the setter
interface ITestCaseLogger       { TestCase TestCase; string? CurrentTestBlock;
                                  Debug(string); Info(string); Critical(string);
                                  TestBlockInput(object); TestBlockOutput(object); }
class     DebugLogger : ITestCaseLogger   // default logger, registered by the TestBuilder ctor
class     TestCaseException : Exception
class     TestBuilder
class     TestCase
internal class Block            // metadata holder — not public
```

> **A detail with real consequences:** `ITestBlock.Log` is get-only; `TestBlock.Log` adds `set`. Property
> injection only fills **writable** properties, so a block implementing `ITestBlock` directly with a
> get-only `Log` silently never receives a logger. That's why Avista's `TestBlocks/TestBlock.cs` declares
> `public ITestCaseLogger Log { get; set; }`.

**The two-phase design is the structural fact to lead with:**

```
PHASE 1 — BUILD    reflect every block, prove every dependency is satisfiable,
                   throw ONE AggregateException listing every problem.
                   No container built, no factory invoked, NO BROWSER.
PHASE 2 — EXECUTE  build the provider, run blocks in order, pipe outputs by type,
                   always run finally blocks, dispose, then throw.
```

### 4.2 `TestBuilder` — the fluent registration API

```csharp
TestBuilder(string testMethodName = null)   // [CallerMemberName] — verified!
```

> **Interview gold:** you write `new TestBuilder()` with no arguments, yet the logs and the Playwright
> trace filenames know the test method name. That's because the single constructor parameter is decorated
> `[CallerMemberName]`, so the **C# compiler** bakes in the calling method's name at compile time.
> Zero reflection cost, zero boilerplate.

| Method | What it does |
|---|---|
| `AddTestCaseName(string)` | Human-readable name (used in log lines and screenshot filenames) |
| `AddTestCaseId(int)` | Azure DevOps test-case ID → links automation to the test plan |
| `AddTestBlock<T>(params object[] args)` | Append a step. `args` become **per-type argument overrides** for that block's `Execute` |
| `AddFinallyBlock<T>(params object[] args)` | Append a teardown step that runs even on failure |
| `AddDependencyService<T>()` | `Services.AddSingleton(typeof(T))` — constructed by DI |
| `AddDependencyService<TService, TImpl>()` | `Services.AddSingleton(typeof(TService), typeof(TImpl))` |
| `AddDependencyService<T>(Func<IServiceProvider, object>)` | `Services.AddSingleton(typeof(T), factory)` — a **factory delegate**, hence lazy (used for `IWebDriver`, `IPage`, `AppInfoSettings`) |
| `AddDependencyInstance(object)` | Register an already-built object under its **runtime** type |
| `AddDependencyInstance<T>(object)` | Register an object under an explicit type `T` |
| `AddLogger<T>()` / `RemoveLogger()` | Swap the `ITestCaseLogger` implementation (`AddLogger` removes any existing one first) |
| `Build()` | Validate the graph → return a `TestCase` |
| `ExecuteTestCase()` | `Build()` + `Execute()` in one call — **present in 2.0.0-beta-8, absent from the checked-out source** |

> **Correction to a common misconception (source-verified):** *every* `AddDependency*` overload uses
> **`AddSingleton`**. There is no `AddScoped` anywhere in the library. Isolation does not come from
> scoping — it comes from each `TestBuilder` owning a **private `ServiceCollection`** and `Execute()`
> calling `BuildServiceProvider()` per test case. So "singleton" here means **one instance per test
> case**, which is exactly why every block shares one browser and different tests never do.
>
> Two more facts from the source: **test blocks are registered `AddTransient`** (in `CreateBlock<T>`), so
> the same block type added twice gets two fresh instances; and the `TestBuilder` constructor calls
> `AddLogger<DebugLogger>()`, so **a logger always exists** unless you explicitly `RemoveLogger()`.

Internals (private, source-verified): `CreateBlock<T>(bool isFinallyBlock, object[] args)`,
`FindExecuteMethod(Type)`, `GatherDependencies(Block, List<Type?>)`,
`CheckContainerForFirstLevelDependency(Type, List<Type?>, string)`; state held privately in
`TestBlocks`, `FinallyBlocks`, `Services` (`IServiceCollection`), `HasLogger`, `ValidationExceptions`.

### 4.3 Convention over configuration: `FindExecuteMethod`

A test block is **not** an interface implementation with a fixed signature. The framework reflects over
the type and finds a method literally named `Execute`. Its parameter list *is* the block's declared
dependency list. That's why blocks are so terse:

```csharp
public class PopulateAccount : TestBlock
{
    public Account Execute(AppInfoSettings info, Account account)   // ← needs 2 things
    {
        account.Populate(info.CCB);
        return account;                                              // ← publishes 1 thing
    }
}
```

Three injection channels exist, all discovered reflectively into `Block`:

| Channel | `Block` field | Used for |
|---|---|---|
| Constructor parameters | `ConstructorParams` | rarely used here — 0 uses in Avista. Only **one** public constructor is allowed |
| **Public *writable* properties** | `PropertyParams` | the base-class conveniences — `SeleniumTestBlock.MyAvista`, `.Driver`, `TestBlock.Log` |
| **`Execute` parameters** | `ExecuteParams` | the per-step declared inputs (the normal case) |

Public **fields** are a fourth possibility that does **not** work — `GatherDependencies` never looks at
them, so `public MyDep Dep;` on a block is silently never injected. (The library author's own comment
asks whether it should at least throw.)

> **Gotcha the source makes explicit:** `TrySetBlockProperties` iterates *every* public writable property
> and `return false` — failing the whole block — if any one can't be resolved, even one `Execute` never
> reads. Add a convenience `public string Foo { get; set; }` to a block and every test using it now needs
> a registered `string`. Get-only properties are skipped with a `Log.Debug("Skipping property … No setter
> found.")`. That's exactly why Avista's `TestBlock.MultiTargetLog` is expression-bodied and get-only:
> ```csharp
> public MultiTargetLogger MultiTargetLog => Log as MultiTargetLogger;   // get-only → never a dependency
> ```

### 4.4 Build-time validation — the killer feature

`Build()` walks every block, gathers its declared dependency types, and checks each one can be satisfied
by either the container or an **earlier** block's return type. Failures accumulate in
`ValidationExceptions` and are thrown as a single `AggregateException` **before a browser is ever
launched** — so you fix every wiring problem in one pass, not one run at a time.

Two source-level details that matter:

- **Validation is order-sensitive by construction.** `GatherDependencies` appends the block's return type
  to the shared `outputs` list *after* checking that block's inputs. So a block can't satisfy itself, and
  a producer registered after its consumer is a validation error — matching runtime behaviour exactly.
  The library's own test `BuildWithExecuteOverrideOutOfOrderReturnThrowsAggregateException` asserts this.
- **Only *first-level* dependencies are validated.** The check asks "is this exact type registered (by
  `ServiceType` **or** `ImplementationType`) or produced by an earlier block?" — never "can it actually be
  constructed?" So a registered type whose own constructor fails surfaces at run time as
  *"Error attempting to activate …"*. The source documents the resulting best practice: register
  infrastructure via `AddDependency*`, and return from blocks only what the block genuinely produces.
  See [the TestFramework deep dive §13](INTELLITECT-TESTFRAMEWORK-INTERNALS.md#13-first-level-vs-second-level-dependencies).

> **Why this matters:** in a traditional Selenium suite, a missing dependency or a mis-ordered step
> surfaces as a `NullReferenceException` 90 seconds into a browser session. Here, "you put `SignIn`
> before `CreateMembership`, so nothing can supply `MyAvistaCredentials`" is a fast, precise,
> pre-flight error.

### 4.5 `TestCase.Execute()` — the execution engine

Source-exact:

```
1.  ServiceCollection.BuildServiceProvider()
2.  provider.CreateScope()                  ← ONE scope for the whole test case
3.  scope.GetService(ITestCaseLogger)  →  TestCase.Log
4.  Log.CurrentTestBlock = ...;  Log.Info("Starting test case: {TestCaseName}")

5.  foreach (Block b in TestBlocks)
      Log.CurrentTestBlock = b.Type.ToString()
      Log.Debug("...{b.Type}...")
      TryGetBlock(scope, b, out instance)          // resolve or activate the block
        && TrySetBlockProperties(scope, b, instance) // property injection
        && TryGetExecuteArguments(scope, b, out args)// build the argument list
        && TryRunBlock(b, instance, args)            // invoke + capture output
      if any step returned false:
          TestBlockException = new Exception(string.Format(...))   // wrapped, with context
          break                                                    // stop the pipeline

6.  foreach (Block b in FinallyBlocks)     ← ALWAYS runs, same 4 steps
      ...
      Log.Critical(FinallyBlockExceptions.LastOrDefault())

7.  Passed = (TestBlockException == null);  Log.Info(...) or Log.Critical(...)
8.  scope.Dispose();  provider.Dispose()   ← browsers/HTTP clients torn down here

9.  Throw policy (ThrowOnFinallyBlockException defaults to TRUE — verified in the TestCase ctor):
      test failed, no finally failures            → throw TestCaseException("Test case failed.",
                                                                            TestBlockException)
      test failed  + finally failures             → FinallyBlockExceptions.Insert(0, testEx)
                                                    throw AggregateException(
                                                      "Test case failed and finally blocks failed.", all)
      test passed  + finally failures             → throw AggregateException(
                                                      "Test case succeeded, but one or more finally
                                                       blocks failed.", finallyExceptions)
```

Five consequences worth memorising:

1. **One provider and one scope per test case.** Because every dependency is registered `AddSingleton`
   into a `ServiceCollection` that belongs to this `TestBuilder` alone, `IWebDriver`, `IPage`, the
   harnesses and `DriverHandler` resolve **once** and every block sees the same instance — while a
   different test method means a different collection, a different provider, and complete isolation.
   Nothing static, nothing shared.
2. **Fail-fast pipeline.** The test-block loop `break`s on the first failure. The finally-block loop
   `continue`s, so *every* teardown block gets a chance even if an earlier one couldn't be activated.
3. **Teardown failures are not swallowed.** Because `ThrowOnFinallyBlockException` defaults to `true`,
   a failed `DeleteMembership` fails the test — you cannot silently leak test data. Note the flag lives on
   `TestCase`, not `TestBuilder`, so opting out requires the two-step `Build()` → set → `Execute()` form.
   Deliberate friction.
4. **Disposal happens after teardown** (`scope.Dispose()` then `services.Dispose()`), so finally blocks
   can still use the browser and HTTP clients — and the provider disposes every `IDisposable` singleton
   it created. Caveat: objects handed in via `AddDependencyInstance` were created by *you*, and
   `Microsoft.Extensions.DependencyInjection` does not dispose what it didn't create — which is why
   Avista's shared HTTP clients live on the `IDisposable` xUnit fixture instead.
5. **Throwing happens after disposal**, so a failure can never leak a browser process.

`Passed` is set `true` only when `TestBlockException is null`. The XML docs note the consequence plainly:
a failing finally block leaves `Passed == true` internally, "but most unit test frameworks will mark the
test failed" — because `Execute()` still throws. And when both fail, the **test** exception is
`Insert(0, …)`-ed, so **`ex.InnerExceptions[0]` is always the real failure** and the rest is cleanup
fallout. That's the first thing to read when triaging a nightly `AggregateException`.

### 4.6 Output chaining — the mechanism (source-exact, `TryRunBlock`)

```csharp
object? output = block.ExecuteMethod.Invoke(blockInstance, executeArgs.ToArray());
if (output is not null)                        // ← a null return publishes NOTHING
{
    Log?.TestBlockOutput(output);
    BlockOutput.Remove(output.GetType());      // last-writer-wins
    BlockOutput.Add(output.GetType(), output);
}
```

`BlockOutput` is a `private Dictionary<Type, object>` on the `TestCase`. So:

- Output is keyed by the **runtime type** of the returned object (a method declared `object Execute()`
  returning an `Account` publishes under `Account`).
- A later block returning the same type **replaces** the earlier value — deliberately: it's how
  `PopulateAccount` upgrades the bare `Account` from `GetAccountFromTurboQuery` into a hydrated one.
- `void`-returning blocks publish nothing (pure action/verification steps).
- **A block returning `null` also publishes nothing** — indistinguishable downstream from `void`, so the
  next consumer fails with "Unable to find execute method argument: {T}". Non-obvious failure mode.

`TryRunBlock` also catches `TargetInvocationException` and records **`ex.InnerException`**. That single
line is why your `Assert.True(...)` failure reaches xUnit as the real assertion exception rather than a
reflection wrapper.

And argument resolution (source-exact, `TryGetExecuteArguments` → `ActivateObject`) per `Execute`
parameter:

```
0. Block.ExecuteArgumentOverrides.TryGetValue(param.ParameterType)   // from AddTestBlock<T>(args)
      ↓ miss  →  ActivateObject(scope, block, type, "execute method argument"):
1.    BlockOutput[type]                       ← a previous block's return value  (CHECKED FIRST)
      ↓ miss
2.    scope.ServiceProvider.GetService(type)  ← the container
      ↓ null
3.    foreach iface in type.GetInterfaces():  ← reverse-lookup: registered as an interface,
        GetServices(iface).First(o => o.GetType() == type)   requested as the concrete type
      ↓ null
4.    error: "Unable to find {constructor argument|property|execute method argument}: {type}"
```

**`BlockOutput` is checked *before* the container** — that's confirmed in the source, and it's the crux
of the design: a block's output **shadows** a registered instance of the same type. If you register an
`Account` *and* a block returns an `Account`, later blocks get the block's one. Intended, and a real
gotcha if you register something a block also produces.

Step 3 is subtler than it looks — it exists so several implementations of one interface can be told apart
by concrete type, and the library's own `ResolverTests` prove it. The cost is that it instantiates every
registered implementation of that interface to inspect its runtime type.

Two distinct error messages tell you which kind of problem you have:
*"Unable to find {member}: {type}"* = nothing registered and no block produced it;
*"Error attempting to activate {member}: {type}: {inner}"* = it **was** registered but its own
construction threw — a second-level dependency failure that build-time validation cannot catch.
The `{member}` token is `"constructor argument"`, `"property"` or `"execute method argument"`, so the
message names the injection channel.

Finally, note what the engine logs for free at this point: `Log.TestBlockInput(obj)` for **every**
resolved property and every resolved `Execute` argument, before the block runs.

That is the whole "magic": **type-keyed dataflow**. `GetAccountFromTurboQuery` returns `Account`;
`PopulateAccount(AppInfoSettings, Account)` receives it; `CreateMembership` returns
`MyAvistaCredentials`; `SignIn(MyAvistaCredentials, ReturnModel)` receives it; and the finally block
`DeleteMembership(MyAvistaCredentials, Membership, Account)` receives both — no wiring code anywhere.

```
GetAccountFromTurboQuery ──Account──┐
                                    ├─> PopulateAccount ──Account──┐
AppInfoSettings (DI) ───────────────┘                              │
                                                                   v
                                          CreateMembership ──MyAvistaCredentials──┐
                                                                                  │
Membership (DI) ──────────────────────────────────────────────────────────────┐   │
ReturnModel (DI) ────────────────────────────────────────────────┐           │   │
                                                                 v           │   v
                                                        NavigateToSignIn     │  SignIn
                                                                             │
                                                    [finally] DeleteMembership <┘
```

### 4.7 Argument overrides — one block, many parameterisations

```csharp
.AddTestBlock<TestBlocks.MyAvista.RNG.UI.VerifyRngEnrollPageUI>("OnlyAbleToInputDollar5Increments")
.AddTestBlock<TestBlocks.MyAvista.RNG.UI.VerifyRngEnrollPageUI>("NotabletoInputMoreThan1000000")
.AddTestBlock<TestBlocks.MyAvista.RNG.UI.VerifyRngEnrollPageUI>("DoesNotAllowLessThan5")
```

The `string` is stored in that block's `ExecuteArgumentOverrides` keyed by `typeof(string)` and beats
both `BlockOutput` and the container — a per-step, per-type override. This is how the suite gets
data-driven behaviour without xUnit `[Theory]` (the codebase has **722 `[Fact]` and 0 `[Theory]`**).

### 4.8 Logging contract

`ITestCaseLogger` is deliberately tiny, and the framework calls it at fixed points:
`Info` on test start/finish, `Debug` before each block, `TestBlockInput` before invoke,
`TestBlockOutput` after invoke, `Critical` on failure. `CurrentTestBlock` is set by the engine, so every
line is automatically attributed to a block without the block knowing anything about logging.
`TestBlock.Log` is property-injected, so any block can add its own `Log.Debug(...)`.

Two implementations in this repo:
- `Utilities/LogToXUnit.cs` — writes to xUnit's `ITestOutputHelper`; serialises inputs/outputs to JSON,
  with a special case: `if (obj is IWebDriver) return "IWebDriver";` (don't try to serialise a browser).
- `Utilities/MultiTargetLogger.cs` — NLog CSV plus domain-specific supplemental logs
  (`AutoPay`, `Payments`, `Outages`) with typed helpers like
  `PaymentInfo(account, confirmation, last4, token, amount)`.

### 4.9 What 2.1.0 adds over 2.0.0-beta-8

The reflected DLL is 2.0.0-beta-8 (Selenium project). The PWR project references **2.1.0** and uses
methods absent from the older assembly — evidence of async support:

- `AddAsyncTestBlock<T>()` — used 19× in `Tests/`
- `AddAsyncFinallyBlock<T>()` — used in `Utilities/TestBuilderExtensions.cs`

Async blocks return `Task` / `Task<T>`:

```csharp
public class NavigateToAlwaysOnPage : PlaywrightTestBlock
{
    public async Task Execute(AppInfoSettings info)
    {
        await Page.GotoAsync($"{info.MyAvista.BaseUrl}/energy-savings/.../always-on-calculator");
        await Expect(MyAvista.AlwaysOn.Header).ToBeVisibleAsync();
    }
}
```

This is what made the Playwright migration possible without redesigning the framework — Playwright's API
is async-only.

---

## 5. Library 2 — IntelliTect.TestTools.Selenate internals

> Summary view. For every method's exact retry set, the `GetElementHandlers()` mechanics, the
> `WaitForEnabled` exception-filter trick, limitations and escape hatches, see
> [INTELLITECT-SELENATE-INTERNALS.md](INTELLITECT-SELENATE-INTERNALS.md).
>
> ```
> ElementHandler.cs     387   single-element interactions (the bulk of the value)
> DriverHandler.cs      217   navigate / windows / frames / alerts / screenshots
> ElementsHandler.cs    203   collections
> HandlerBase.cs         80   timeout / polling / DefaultWait factory
> WebDriverFactory.cs    75   browser construction
> ElementBase.cs         32   locator + search context
> BrowserType.cs         25   enum
>                     ─────
>                      1,019   netstandard2.0 · Selenium.WebDriver 4.13.1
> ```

`IntelliTect.TestTools.Selenate` **v3.1.0.6**, sitting on `Selenium.WebDriver` 4.x. It is small — 7 public
types — and every one earns its place.

### 5.1 Type hierarchy

```
                 HandlerBase                     (IWebDriver WrappedDriver, TimeSpan Timeout,
                 ├── DriverHandler                TimeSpan PollingInterval, DefaultWait<IWebDriver> Wait,
                 └── ElementBase                  T SetTimeout<T>(TimeSpan), T SetPollingInterval<T>(TimeSpan))
                     ├── ElementHandler
                     └── ElementsHandler

    WebDriverFactory(BrowserType) → IWebDriver
    enum BrowserType { Chrome, HeadlessChrome, Firefox, Edge }
```

**Defaults (verified by decoding the `HandlerBase` constructor's IL constants):**

```
Timeout         = TimeSpan.FromSeconds(15)
PollingInterval = TimeSpan.FromMilliseconds(100)
```

The constructor also guards `driver` with `ArgumentNullException`.

### 5.2 The core idea: handlers are *lazy locator descriptors*, not elements

A classic POM property returns a resolved element:

```csharp
// TRADITIONAL — resolves NOW; goes stale the moment the DOM re-renders
public IWebElement SignInButton => Browser.FindElement(By.Id("sign-in"));
```

Selenate's property returns a *handler* that holds only `(driver, By, timeout, pollingInterval)`:

```csharp
// SELENATE — resolves at the moment of use, with retry
public ElementHandler SignInButton => new ElementHandler(_Driver, By.Id("sign-in"));
```

Nothing touches the browser until you call `.Click()`, `.Text()`, `.WaitForDisplayed()`. Each call
re-locates the element inside a wait loop. **`StaleElementReferenceException` becomes structurally
impossible to leak** for single-shot interactions, because the element reference is never held across
a re-render.

This is also why declaring 1,334 `ElementHandler` properties across 83 page objects costs nothing at
runtime: they're just tiny value-ish objects created on demand.

### 5.3 The retry engine — per-operation ignored exceptions

Every operation builds a fresh `DefaultWait<IWebDriver>` via `ElementWait()`, calls
`IgnoreExceptionTypes(...)` with a set chosen **for that specific operation**, and then `Until(...)`.
From the source — 14 distinct sets:

| Operation | Ignored (i.e. retried) exceptions |
|---|---|
| `Click()` | `NoSuchElement`, `InvalidElementState`, `ElementNotVisible`, `StaleElementReference`, **`ElementClickIntercepted`** |
| `SendKeys(s)` | `NoSuchElement`, `InvalidElementState`, `ElementNotVisible`, `StaleElementReference`, `ElementNotInteractable` |
| `Clear()` | `NoSuchElement`, `InvalidElementState`, `StaleElementReference` |
| `Text()` | `NoSuchElement`, `InvalidElementState`, `ElementNotVisible`, `StaleElementReference` |
| `GetAttribute(name)` | `NoSuchElement`, `InvalidElementState`, `StaleElementReference` |
| `GetWebElement()` | `NoSuchElement`, `StaleElementReference` |
| `WaitForDisplayed()` | `NoSuchElement`, `StaleElementReference` |
| `WaitForNotDisplayed()` | `StaleElementReference` *(deliberately **not** `NoSuchElement` — absence is the success condition)* |
| `WaitForEnabled()` / `WaitForDisabled()` | `NoSuchElement`, `StaleElementReference` |
| `FindElement(By)` / `FindElements(By)` | `NoSuchElement` |
| `IgnoreAllWebdriverExceptions(true)` | **+ `WebDriverException`** — the base of nearly everything. Docs say "as sparingly as possible"; Avista uses it **0 times** |
| `ElementsHandler.ContainsText(s)` | `NoSuchElement` |
| `ElementsHandler.GetSingleWebElement` / `GetAllWebElements` | `NoSuchElement` |
| `DriverHandler.SwitchToAlert()` | `NoAlertPresent`, `UnhandledAlert` |
| `DriverHandler.SwitchToWindow(t)` | `NoSuchWindow` |
| `DriverHandler.SwitchToIFrame(By[])` | `NoSuchFrame`, `InvalidOperation`, `StaleElementReference`, `NotFound` |
| `NavigateToPage` / `GetWindowTitle` / `TakeScreenshot` | *none — no wait at all* |

> **Version note:** the shipped 3.1.0.6 binary lists `ElementNotInteractableException` where the
> checked-out source lists `ElementNotVisibleException` for `Click`/`SendKeys`/`Text`. These are
> near-equivalent, because in Selenium 4 `ElementNotVisibleException` **derives from**
> `ElementNotInteractableException` — the binary's list is simply the broader, non-redundant one.

Four details worth calling out in an interview:

- **`ElementClickIntercepted` is retried only for `Click()`.** That's the "a sticky header/overlay/spinner
  was over the button" error. Retrying it for 15s is precisely the right cure and needs no
  `Thread.Sleep`, no `ExpectedConditions.ElementToBeClickable`, no JS-executor click hack.
- **`WaitForNotDisplayed()` does *not* ignore `NoSuchElement`** — because an element that vanished from
  the DOM *is* the desired outcome. It *catches* `NoSuchElementException` and returns `true`. A wrapper
  with one blanket ignore-list literally cannot express a negative wait: the retry loop would swallow the
  very signal you're waiting for.
- **`WaitForEnabled()` uses an exception filter to distinguish "not found" from "found but disabled":**
  `catch (WebDriverTimeoutException ex) when (ex.InnerException is null) { return false; }`. Selenium
  attaches the last swallowed exception to the timeout, so a **null** inner exception means no exception
  ever occurred — the element was found on every poll and simply reported `Enabled == false`. The source
  comment says exactly that. This is the detail that shows someone thought hard about the design.
- **`WaitForDisplayed()` re-throws on persistent staleness:**
  `when (ex.InnerException is not StaleElementReferenceException)`. "Never appeared" → `false`, an
  ordinary assertion result. "Continuously stale for 15 seconds" → propagate, because that's a
  pathological page, not an answer.

**`Wait` is an expression-bodied property**, so each access constructs a *new* `DefaultWait`. That's
required: `IgnoreExceptionTypes` mutates the wait, so a cached one would leak `Click()`'s ignore-list into
`Text()`.

### 5.4 Fluent, chainable per-call configuration

`SetTimeout` / `SetTimeoutSeconds` / `SetPollingInterval` / `SetPollingIntervalMilliseconds` /
`SetLocator` / `SetSearchContext` / `IgnoreAllWebdriverExceptions(bool)` all return the handler, so a
single slow element can be tuned inline **without changing the page object or a global timeout**:

```csharp
Assert.True(MyAvista.AccountSummary.MakePaymentBtn.SetTimeoutSeconds(60).WaitForEnabled(),
    "Assert Failed : Make Payment Button on Account Summary did not appear when expected.");
```

`IgnoreAllWebdriverExceptions(true)` (field `_IgnoreExceptions`) is the escape hatch for genuinely
hostile widgets. `SetSearchContext(ISearchContext)` scopes a handler to a parent element — the basis of
component-scoped locators.

### 5.5 `ElementsHandler` — collections done properly

```csharp
bool ContainsText(string)                                    // polls until any element's text == value (exact, not Contains)
IEnumerable<ElementHandler> GetElementHandlers()             // collection → individually retryable handlers
IWebElement  GetSingleWebElement(Func<IWebElement,bool>)     // predicate; throws unless exactly 1 match
IList<IWebElement> GetAllWebElements(Func<IWebElement,bool>) // predicate; waits until ≥1 match
```

`GetElementHandlers()` is the important one, and cleverer than the name suggests. It **synthesises an
indexed locator per element** — `:nth-of-type(n)` for CSS, `[n]` for XPath — so each item is a full
`ElementHandler` with its own retry semantics rather than a snapshot `IWebElement` that goes stale when the
list re-renders. It's a lazy `yield return` iterator that probes each index with `WaitForDisplayed()` and
`yield break`s on the first miss.

Three practical consequences from the source:

- **Termination costs a full timeout** — after the last real element it probes one index too far and waits
  the entire timeout for something that will never appear. Hence the two Avista idioms:
  ```csharp
  WalletItemRows.SetTimeoutSeconds(3).GetElementHandlers()          // short timeout for the dead probe
  MyAvista.BidgelyUsageChartsPage.UsageCircles.GetElementHandlers().Take(12).ToList()   // bounded
  ```
- **CSS and XPath only.** `Locator.Mechanism` is compared against the literal strings `"css selector"` and
  `"xpath"`; anything else throws `ArgumentException`. `By.Id`, `By.Name`, `By.TagName`, `By.LinkText` and
  `By.PartialLinkText` don't work.
- `:nth-of-type` counts same-tag siblings, **not** all children — mixed-tag containers index differently
  than you might expect.

`GetAllWebElements` is for read-only inspection and counting; the XML doc explicitly steers you to
`GetElementHandlers` when you'll act on the results.

> **Version drift, and a real action item:** the checked-out source has **`GetElementHandlers()`** with no
> parameters; the shipped 3.1.0.6 binary has **`GetElementHandlers(By)`**. Avista's code contains calls of
> **both** shapes — parameterless in `ManagePayments.cs`, `VerifyContactUsReasonDropDown.cs`,
> `GlobalActionHelpers.cs` and others; with a `By` in
> `TestBlocks/MyAvista/NexantPortal/FillApplicationPartially.cs` (three call sites). Those cannot both
> compile against one Selenate version — worth checking what each project actually restores
> (`obj/project.assets.json`).

### 5.6 `DriverHandler` — session-level operations

```csharp
NavigateToPage(Uri | string)      SwitchToWindow(string)     SwitchToAlert() → IAlert
GetWindowTitle()                  SwitchToIFrame(params By[])  // nested-frame path in one call
FindElement(By) → ElementHandler  FindElements(By) → ElementsHandler
SetScreenshotLocation(FileInfo)   TakeScreenshot()
WrappedDriver                     // raw IWebDriver escape hatch
```

`SwitchToIFrame(By[])` taking a *path* of frames, with retries, is a small but real quality-of-life win
over `driver.SwitchTo().Frame(...)` chains. `WrappedDriver` matters: the framework never traps you —
`TestBlocks/MyAvista/Login/UI/SignIn.cs` reaches through it to use Selenium 4's CDP
`INetwork` request interception (stubbing `/account/contactLastUpdated` with a 200) — something the
wrapper doesn't model.

### 5.7 `WebDriverFactory`

`new WebDriverFactory(BrowserType.Chrome).GetDriver()` — encapsulates driver construction and options.
This repo wraps it once more in `Tests/SelenateFactory.cs` to expose DI-shaped factory delegates:

```csharp
public Func<IServiceProvider, IWebDriver> ChromeBrowser { get; }        // → new WebDriverFactory(BrowserType.Chrome).GetDriver()
public Func<IServiceProvider, IWebDriver> ChromeHeadlessBrowser { get; } // → BrowserType.HeadlessChrome
```

Switching the whole suite from headed to headless is a one-line change in
`Utilities/TestBuilderExtensions.cs`.

**What the factory decides for you, whether you asked or not** (from the source):

| Setting | Effect |
|---|---|
| `driver.Manage().Window.Maximize()` | Every session is maximised — responsive-breakpoint tests must resize afterwards |
| `Timeouts().PageLoad = 2 minutes` | A slow navigation blocks far longer than the 15s element timeout. Different budget entirely |
| `credentials_enable_service: false`, `profile.password_manager_enabled: false` | Suppresses Chrome's "Save password?" bubble — which would otherwise **intercept clicks** on login tests |
| `--no-sandbox` | Required in most CI containers |
| `--disable-infobars` | Hides the "controlled by automated test software" banner |
| `--disable-extension` | Likely a typo — the real Chrome flag is `--disable-extensions` (plural), so this is probably a no-op |
| `Directory.GetCurrentDirectory()` | The **driver executable** must be in the test output folder — hence the `Selenium.WebDriver.ChromeDriver` package reference |
| Edge only: `UnhandledPromptBehavior.Accept` | Auto-accepts unexpected JS dialogs — an Edge-only inconsistency |

`WebDriverFactory` is **not** `IDisposable`, and its doc says "Do not forget to dispose of your driver."
In Avista that's automatic: the driver is a singleton in the TestFramework container, so
`ServiceProvider.Dispose()` at the end of `TestCase.Execute()` disposes it — *after* the finally blocks
have run. Note also there is **no headless Firefox or Edge** in `BrowserType`, only `HeadlessChrome`.

---

## 6. How a test actually runs (end-to-end trace)

Take `Tests/AlwaysOnTests/AlwaysOnUITests.cs → AlwaysOnVerifyUi()` (AzDO case 471315).

```mermaid
sequenceDiagram
    participant X as xUnit
    participant T as AlwaysOnUITests
    participant B as TestBuilder
    participant C as TestCase
    participant D as DI scope
    participant BL as Blocks
    participant H as Harness
    participant S as Selenate
    participant A as MyAvista app

    X->>T: ctor(ITestOutputHelper, QueryUtilitiesFixture)
    T->>T: AppInfoSettingsFactory / SelenateFactory
    X->>T: AlwaysOnVerifyUi()
    T->>B: new TestBuilder()  [CallerMemberName = "AlwaysOnVerifyUi"]
    T->>B: AddCSVLogger / AddTestCaseId(471315)
    T->>B: AddDependencyService<AppInfoSettings>(factory)
    T->>B: AddTurboQueryDependencies(Fixture, query)
    T->>B: AddMyAvistaHarness()  → IWebDriver, IPage, harness, DriverHandler, models, finally-block
    T->>B: AddMembershipDependencies(Fixture, AppInfoFactory)
    T->>B: AddTestBlock × 6, AddFinallyBlock × 2
    T->>B: Build()
    B->>B: reflect Execute methods, gather + validate deps
    B-->>T: TestCase
    T->>C: Execute()
    C->>D: BuildServiceProvider().CreateScope()
    D-->>C: ITestCaseLogger (MultiTargetLogger)
    C->>BL: GetAccountFromTurboQuery.Execute(info, tq, query)
    BL-->>C: Account  (BlockOutput[Account])
    C->>BL: PopulateAccount.Execute(info, Account)
    BL-->>C: Account (replaces)
    C->>BL: CreateMembership.Execute(info, Account, Membership)
    BL-->>C: MyAvistaCredentials
    C->>BL: NavigateToSignIn.Execute(info, ReturnModel)
    Note over D: first touch of DriverHandler → factory → Chrome launches
    BL->>H: MyAvista.SignIn.SignInButton
    H->>S: ElementHandler.WaitForEnabled()
    S->>A: locate + poll (15s / 100ms)
    C->>BL: SignIn.Execute(MyAvistaCredentials, ReturnModel)
    BL->>S: SendKeys / Click / GetWindowTitle
    C->>BL: NavigateToAlwaysOnPage → VerifyUiElements
    Note over C: any throw → TestBlockException, pipeline stops
    C->>BL: [finally] DeleteMembership.Execute(creds, Membership, Account)
    C->>BL: [finally] UploadCSVLoggerFile.Execute(TestCase, info)
    C->>D: scope.Dispose() → browser closed, clients disposed
    C-->>X: pass, or TestCaseException / AggregateException
```

Note the ordering subtlety: **Chrome doesn't launch until the first block that needs it.** The three
data-setup blocks (`GetAccountFromTurboQuery`, `PopulateAccount`, `CreateMembership`) are pure
DB/API work; because `IWebDriver` is registered via a *factory delegate* and resolved lazily by the
scope, no browser exists during setup. If setup fails, you never paid for a browser.

---

## 7. Test format — anatomy, templates, conventions

### 7.1 Class-level scaffolding

```csharp
[Collection("Data Collection")]          // on BaseTest — see below
public class BaseTest
{
    public BaseTest(ITestOutputHelper output, QueryUtilitiesFixture fixture)
    {
        XUnitOutput      = output;
        Fixture          = fixture;
        AppInfoFactory   = new AppInfoSettingsFactory(output);
        WebDriverFactory = new SelenateFactory();
    }
    protected ITestOutputHelper      XUnitOutput      { get; }
    protected QueryUtilitiesFixture  Fixture          { get; }
    protected AppInfoSettingsFactory AppInfoFactory   { get; }
    protected SelenateFactory        WebDriverFactory { get; }
}
```

- `[CollectionDefinition("Data Collection")] class DataCollection : ICollectionFixture<QueryUtilitiesFixture>`
  (`Utilities/DataCollection.cs`) makes `QueryUtilitiesFixture` a **collection fixture** — one instance
  shared by every test class in the collection, so the expensive HTTP clients, certificates and DB
  connections are created once per run. It also means those tests **do not run in parallel** (xUnit
  serialises within a collection) — deliberate, because they hit shared CCB data.
- `ExtendedBaseTest : BaseTest` adds domain helpers (e.g. `AdjustAndReturnExtraDays` skipping weekends
  and CCB holiday dates) for tests that need business-calendar arithmetic.

### 7.2 The canonical test method

```csharp
[Fact]
// Associated AzureDevOps Test Case ID: 471315
public void AlwaysOnVerifyUi()
{
    // 1. DATA SHAPE — declare the kind of account this test needs (not a hardcoded account number)
    Query query = new Query()
        .HasServiceAgreementIn(SaStatus.Active, SaType.ResGasOr)
        .DoesNotHaveSeverence(SeverenceStatus.Active);

    // 2. SHARED MUTABLE STATE passed through the pipeline
    ScreenshotModel model = new ScreenshotModel { };

    // 3. PIPELINE
    TestBuilder test = new TestBuilder()
        // 3a. cross-cutting
        .AddCSVLogger()
        .AddTestCaseId(471315)
        // 3b. dependencies
        .AddDependencyService<AppInfoSettings>(AppInfoFactory.AppInfo)
        .AddTurboQueryDependencies(Fixture, query)
        .AddMyAvistaHarness()
        .AddMembershipDependencies(Fixture, AppInfoFactory)
        .AddDependencyInstance(model)
        // 3c. steps: data setup → navigate → act → verify
        .AddTestBlock<TestBlocks.CCB.DB.GetAccountFromTurboQuery>()
        .AddTestBlock<TestBlocks.CCB.DB.PopulateAccount>()
        .AddTestBlock<TestBlocks.MyAvista.Setup.CreateMembership>()
        .AddTestBlock<TestBlocks.MyAvista.Login.UI.NavigateToSignIn>()
        .AddTestBlock<TestBlocks.MyAvista.Login.UI.SignIn>()
        .AddTestBlock<TestBlocks.MyAvista.AlwaysOn.NavigateToAlwaysOnPage>()
        .AddTestBlock<TestBlocks.MyAvista.AlwaysOn.VerifyUiElements>()
        // 3d. teardown
        .AddFinallyBlock<TestBlocks.MyAvista.Teardown.DeleteMembership>()
        .AddFinallyBlock<TestBlocks.UploadCSVLoggerFile>();

    test.Build().Execute();
}
```

**Rules the codebase follows:**

| Convention | Detail |
|---|---|
| Base class | `BaseTest` (or `ExtendedBaseTest`) with the two-arg constructor |
| Attribute | `[Fact]` — always. 722 facts, 0 theories; parameterisation happens via `AddTestBlock<T>(arg)` |
| Priority tag | `[Trait("P","1")]` on some tests for CI filtering |
| Traceability | `.AddTestCaseId(nnnnnn)` **and** a `// Associated AzureDevOps Test Case ID: nnnnnn` comment |
| Logger first | `.AddCSVLogger()` (or `.AddXunitLogger(XUnitOutput)`) at the top of the chain |
| Order | logger → id → dependencies → test blocks → finally blocks |
| No assertions in tests | test methods contain **zero** `Assert` — assertions live in blocks |
| No `Thread.Sleep` in tests | waiting is Selenate's/Playwright's job |
| Termination | `test.Build().Execute();` |
| File layout | `Tests/<Feature>/<Feature>{UI,API}Tests.cs` — UI and API tests are separate classes |

### 7.3 The extension-method idiom (very important)

Raw `TestBuilder` calls would be repetitive, so `Utilities/TestBuilderExtensions.cs` defines
**domain-specific bundles**. `AddMyAvistaHarness()` alone registers eight things:

```csharp
public static TestBuilder AddMyAvistaHarness(this TestBuilder builder,
    ReturnModel returnModel = null, ScreenshotModel sModel = null)
{
    returnModel ??= new ReturnModel();
    sModel      ??= new ScreenshotModel();
    PlaywrightFactory pwFactory = new PlaywrightFactory();
    builder
        .AddDependencyService<IWebDriver>(new SelenateFactory().ChromeBrowser)
        .AddDependencyInstance(pwFactory)                    // Playwright disposal-order workaround
        .AddDependencyService<IPage>(pwFactory.ChromeBrowser)
        .AddDependencyService<MyAvistaHarness>()             // Selenium harness
        .AddDependencyService<Harness.MyAvista.Frontend.UI.Harness>()  // Playwright harness
        .AddDependencyService<DriverHandler>()
        .AddDependencyInstance(sModel)
        .AddDependencyInstance(returnModel)
        .AddAsyncFinallyBlock<TestBlocks.StopPlaywrightTrace>();
    return builder;
}
```

Usage counts across `Tests/`: `AddTestBlock` **4,720** · `AddDependencyInstance` **1,165** ·
`AddFinallyBlock` **1,093** · `AddDependencyService` **744** · `AddCSVLogger` **619** ·
`AddTestCaseId` **616** · `AddTurboQueryDependencies` **507** · `AddMembershipDependencies` **464** ·
`AddMyAvistaHarness` **387** · `AddManageWalletDependencies` **108** · `AddOutageDependencies` **30** ·
`AddAsyncTestBlock` **19**.

> One extension method is the seam for a suite-wide change. Headless everywhere? Add tracing to every
> test? Swap the harness? One edit in `TestBuilderExtensions.cs` reaches 387 tests.

---

## 8. Test blocks — the four flavours

Base classes in `TestBlocks/`:

```csharp
public class TestBlock : ITestBlock
{
    public ITestCaseLogger Log { get; set; }                       // property-injected
    public MultiTargetLogger MultiTargetLog => Log as MultiTargetLogger;  // null-safe downcast
}

public class SeleniumTestBlock : TestBlock
{
    public MyAvistaHarness MyAvista { get; set; }                  // property-injected
    public DriverHandler   Driver   { get; set; }
}

public class PlaywrightTestBlock : TestBlock
{
    public MyAvistaHarness MyAvista { get; set; }   // alias → ...UI.Harness
    public IPage           Page     { get; set; }
    protected static ILocatorAssertions Expect(ILocator l) => Assertions.Expect(l);
    protected static IPageAssertions    Expect(IPage p)    => Assertions.Expect(p);
    protected static IAPIResponseAssertions Expect(IAPIResponse r) => Assertions.Expect(r);
}
```

### (a) Selenium UI block

```csharp
public class NavigateToSignIn : SeleniumTestBlock
{
    public void Execute(AppInfoSettings info, ReturnModel model)
    {
        Driver.NavigateToPage(new Uri($"{info.MyAvista.BaseUrl}{model.QueryStringReturnUrl}"));
        Assert.True(MyAvista.SignIn.SignInButton.WaitForEnabled(),
            "Assert Failed : Sign in button is not enabled.");
    }
}
```

### (b) Playwright UI block (async)

```csharp
public class NavigateToAlwaysOnPage : PlaywrightTestBlock
{
    public async Task Execute(AppInfoSettings info)
    {
        await Page.GotoAsync($"{info.MyAvista.BaseUrl}/energy-savings/savings-tools/always-on/always-on-calculator");
        await Expect(MyAvista.AlwaysOn.Header).ToBeVisibleAsync();
    }
}
```

### (c) API block

```csharp
public class Login : TestBlock                      // no browser needed at all
{
    public AuthResponse Execute(AppInfoSettings info, MyAvistaCredentials creds)
    {
        var calls = new AuthenticationCalls(info.GatewayApi.BaseUrl, Log);
        LoginResponse response = calls.Login(creds.Email, creds.Password);
        Assert.NotNull(response);
        Assert.Equal(HttpStatusCode.OK, response.StatusCode);
        Assert.True(string.IsNullOrWhiteSpace(response.ErrorMessage), $"...{response.ErrorMessage}");
        Assert.NotEmpty(response.AuthToken);
        return new AuthResponse { AuthToken = response.AuthToken, RefreshToken = response.RefreshToken };
    }
}
```

### (d) Data / DB block

```csharp
public class GetAccountFromTurboQuery : TestBlock
{
    public Account Execute(AppInfoSettings info, TurboQuery tq, Query query)
    {
        string[] accts = tq.GetAccount(query, info.CCB.Env);
        Random r = new Random();
        var acct = new Account { Id = accts[r.Next(0, accts.Length - 1)] };
        Console.WriteLine($"Found account ID: {acct.Id}");
        return acct;
    }
}
```

### Block conventions

| Rule | Why |
|---|---|
| One class per file, named as a **verb phrase** (`VerifyPendingPayment`, `NavigateToSignIn`, `DeleteMembership`) | The test method reads as a sentence |
| Exactly one `public ... Execute(...)` | The framework finds it by name |
| Declare inputs as `Execute` parameters | That's the dependency contract, validated at `Build()` |
| Return the artifact the next block needs; `void` for pure actions/verifications | Type-keyed dataflow |
| Assertions **inside** blocks, with a message string | The failing block name is already in the log; the message says why |
| Folder = domain, subfolder = channel: `TestBlocks/MyAvista/Payment/{UI,Controllers}` | UI and API variants of the same flow sit side by side |
| Teardown blocks are ordinary blocks — only the registration differs | `AddFinallyBlock<T>()` vs `AddTestBlock<T>()` |

Infrastructure blocks worth knowing: `TakeScreenshot` (zoom to 0.7 → capture → restore → upload every
queued screenshot to AzDO), `StopPlaywrightTrace` (writes `traces/{TestMethodName}_{timestamp}.zip`),
`CleanupChrome` (`Driver.WrappedDriver.Close()`), `UploadCSVLoggerFile`.

---

## 9. The harness layer

`Harness/` is the only layer that *knows the application*. Four kinds of thing live there:

**1. UI page objects** — `Harness/MyAvista/Frontend/UI/**` (83 files)

Two base classes, one per browser stack:

```csharp
public class Page     { public Page(IWebDriver driver)  { Driver = driver; } protected IWebDriver Driver { get; } }
public class BasePage { public BasePage(IPage page)     { Page   = page;   } protected IPage      Page   { get; } }
```

`BasePage` also carries the generic row-polling helper used by Playwright table objects:

```csharp
protected async Task<List<T>> GetData<T>(ILocator rowsLocator, int minimumExpectedRows = 1,
                                         int timeOutInSeconds = 30) where T : BaseRow
```

…which re-reads `AllAsync()` in a loop, rebuilding row wrappers each pass via
`Activator.CreateInstance(typeof(T), [row])` so a table that renders incrementally is handled without
a fixed sleep.

Aggregators — **the Facade**:

- `MyAvistaHarness : Page` — ~45 lazily-created Selenium page-object properties
  (`public SignInPage SignIn => new SignInPage(Driver);`)
- `Harness : BasePage` — the Playwright twin, currently 3 live properties and ~45 commented out
  (migration progress made visible in code)

Locator style: `ElementHandler` properties with `By` (Selenium side) vs `ILocator` with semantic,
accessibility-first selectors on the Playwright side:

```csharp
public ILocator Header => Page.GetByRole(AriaRole.Heading,
    new PageGetByRoleOptions { Name = "Always On Calculator" });
public ILocator MarketingPageLink => Page.GetByRole(AriaRole.Link,
    new PageGetByRoleOptions { Name = "Learn more about always on" });
```

Row objects — the **composite/row-wrapper** pattern (`BaseRow(ILocator Row)`), so each table row exposes
its own child locators scoped to that row:

```csharp
public class DevicesListRow : BaseRow
{
    public ILocator CheckBox      => Row.Locator("css=input[type='checkbox']");
    public ILocator QuantityInput => Row.Locator("css=input[type='number']");
    public ILocator AverageKwhPerYear => Row.Locator("css=td:nth-of-type(3)>span.Device-Energy-Cost");
}
```

`GetDynamicElement` + `ElementComponentsModel` handle runtime-templated locators
(`"{Value1}"` placeholder + a `locator`/`value` pair → `By` via a locator-type switch) — a small
**Factory** for data-driven selectors.

**2. REST controllers** — `Harness/MyAvista/Frontend/Controllers/**`, `.../WebServices/Gateway/**`

```csharp
public class AccountController : WebService
{
    public AccountController(Uri baseUrl, ITestCaseLogger log) : base(baseUrl, log) { }
    public AccountController(IRestClient client, ITestCaseLogger log) : base(client, log) { }

    public LoginResponse Login(string username, string password, string returnUrl = null, string verificationToken = "")
    {
        var request = new RestRequest("/account/login", Method.POST);
        request.AddJsonBody(new { username, password, returnUrl, verificationToken });
        return CallService<LoginResponse>(request);   // base class does send + deserialise + log
    }
}
```

Note the controllers take an `ITestCaseLogger` — **the framework's logger reaches all the way down into
the HTTP layer**, so request/response detail lands in the same per-test log as UI steps.

**3. DB queries** — `Harness/CCB/DB/Queries/*.cs`, `Harness/MyAvista/DB/*.cs`, `Harness/GIS/DB/*.cs`
(Oracle CCB/MDM, MSSQL Sitecore). Used for arrange (find data) and assert (verify the back end actually
changed) — e.g. `VerifyAutoPayIsNotActiveInCCB`, `VerifyCLBStatusInDB`, `VerifyOutageStatusInDB`.

**4. Service clients** — IWS / BUS / Gateway / MuleSoft models + services.

> **This is why the suite is "integration tests", not "UI tests".** A single test can drive the browser,
> then assert against Oracle, then call the Gateway API to confirm the same fact through a third channel.
> `Harness/IQueryFilter.cs` + `Harness/GIS/TurboQueryFilters/FilterOutRolledUpIncidents.cs` even let a
> **Strategy** be injected to post-filter candidate data (`AddTurboQueryDependencies<T>` registers
> `IQueryFilter → T`).

---

## 10. Dependency injection: what is registered and how it resolves

### What gets registered in a typical UI test

| Registered thing | How | Lifetime/notes |
|---|---|---|
| `AppInfoSettings` | `AddDependencyService<AppInfoSettings>(AppInfoFactory.AppInfo)` | factory delegate → reads env JSON |
| `IWebDriver` | `AddDependencyService<IWebDriver>(SelenateFactory.ChromeBrowser)` | factory → **lazy** Chrome launch |
| `IPage` | `AddDependencyService<IPage>(pwFactory.ChromeBrowser)` | factory → Playwright page + tracing start |
| `PlaywrightFactory` | `AddDependencyInstance(pwFactory)` | instance, so DI disposes it in the right order |
| `MyAvistaHarness`, `Harness` | `AddDependencyService<T>()` | DI-constructed from `IWebDriver` / `IPage` |
| `DriverHandler` | `AddDependencyService<DriverHandler>()` | DI-constructed from `IWebDriver` |
| `TurboQuery`, `Query`, `List<Query>` | `AddDependencyInstance(...)` | built from the collection fixture's clients |
| `IQueryFilter → TFilter` | `AddDependencyService<IQueryFilter, T>()` | Strategy |
| `Membership`, `ManageWallet`, `ManageOutages` | `AddDependencyInstance(new ...)` | need certificates/clients from the fixture |
| `ReturnModel`, `ScreenshotModel`, feature models | `AddDependencyInstance(...)` | **shared mutable state** across blocks |
| `ITestOutputHelper` | `AddDependencyInstance(xunitOutput)` | so `LogToXUnit` can be DI-constructed |
| `ITestCaseLogger` | `AddLogger<MultiTargetLogger>()` / `AddLogger<LogToXUnit>()` | resolved first, before any block |
| `TestCase` | *by the framework* | `PlaywrightFactory` pulls it out to name the trace file |

### Resolution order for an `Execute` parameter

```
1. Block.ExecuteArgumentOverrides[paramType]      ← from AddTestBlock<T>(args)   [highest priority]
2. TestCase.BlockOutput[paramType]                ← a previous block returned this type
3. the DI scope (IServiceProvider)                ← AddDependency* registrations
4. special case: ITestCaseLogger → the live logger
   otherwise → validation error at Build() time
```

Two things to internalise:

- **Type is the key, not the name.** Two distinct concepts must be two distinct types. This is why the
  codebase creates thin model types (`ReturnModel`, `ScreenshotModel`, `AlwaysOnModel`,
  `EligibleCheckModel`) rather than passing `string`s and `bool`s around. A pipeline with two
  meaningful `string`s is ambiguous — a real design constraint of this framework.
- **`AddDependencyInstance(model)` is intentional shared mutable state.** `ScreenshotModel` accumulates
  `Dictionary<FileInfo,string>` entries across blocks; the final `TakeScreenshot` block uploads them all.
  Same object, many writers, one reader at the end.

---

## 11. Configuration & environments

```
Tests/envsettings.json                 → { "TestEnvironment": "CUSTOM", "Video": false, "ATM": false }
Tests/appinfosettings.<ENV>.json       → 14 environments: CLN, CUSTOM, DEV0363, INT, MOD, PER, PROD,
                                          NW0105, NW0110, NW0186, NW0575, NW0717, NW0718, NW0719
AppInfo/*.cs                           → typed POCOs: CcbInfo, MyAvistaInfo, GatewayApiInfo, BusInfo,
                                          GisInfo, MDMInfo, NrtInfo, AwsOutageInfo, SalesForceAPiInfo
```

`Tests/AppInfoSettingsFactory.cs` resolution order:

1. Read `Tests/envsettings.json` → `EnvSettings`.
2. **Override from environment variables**: `TEST_ENVIRONMENT` ?? `AvistaEnvironment`; also `VIDEO`, `ATM`.
3. If `TestEnvironment == "FromTestRun"` → call Azure DevOps, find the current test run, read
   `configuration.name`, and use its last token as the environment. *(CI decides the environment from the
   test plan configuration — no code or file change to retarget a run.)*
4. Load `Tests/appinfosettings.{env}.json`, throw `FileNotFoundException` if missing.
5. Deserialise to `AppInfoSettings` and cache in a `static` field.

Every URL, Oracle host/SID/port, service endpoint and file share is per-environment JSON. Secrets are
**not** in the JSON — they come from environment variables set by the pipeline
(`ORACLE_MEMBERSHIP_PASSWORD`, `CCB_DB_PASSWORD`, `MYAVISTA_CLIENT_CERT_PASSWORD`, `MULESOFT_SECRET`,
`SAC00_TFS_AUTOTST_PASSWORD`).

Blocks never read config files — they receive `AppInfoSettings` as an `Execute` parameter. That's why the
same 890 blocks run unmodified against MOD, INT, PER, PROD and a dozen dev slices.

---

## 12. Test data strategy — TurboQuery

The hardest problem in enterprise UI automation isn't clicking — it's **finding an account that satisfies
the preconditions**. This suite doesn't hardcode account numbers; it *describes* the account:

```csharp
Query query = new Query()
    .PersonHasOneAccountWithoutCotenants()
    .HasServiceAgreementIn(SaStatus.Active, SaType.ResElecWa)
    .HasPersonAndPhone(Relationship.MAIN, PhoneType.PRIMARY)
    .DoesNotHaveSeverence(SeverenceStatus.Active)
    .DoesNotHaveCollections();
```

`Query` is a bag of named `Clause`s with parameters (`QueryUtilities/Query.cs`); the fluent methods in
`QueryUtilities/Clauses` are extension methods that add clauses. `TurboQuery` (`QueryUtilities/TurboQuery.cs`)
is a REST client for an internal service at `http://atm/`: it fetches the clause catalogue
(`api/Clause/list`), resolves the environment, saves a query, attaches the clauses, and returns matching
account IDs. `GetAccountFromTurboQuery` then picks one (currently randomly, with a `// TEMPORARY CHANGE`
note about repeated results).

Then the pipeline **creates** the state it needs rather than assuming it:
`CreateMembership` → run the test → `[finally] DeleteMembership`. Setup/teardown symmetry is the reason
the suite can run nightly against a shared environment without poisoning it. (There's even an opt-out:
`DeleteMembership` skips emails containing `@keep`.)

`QueryUtilitiesFixture` (collection fixture) lazily creates and disposes `HttpClient`s, the TurboQuery
client, the Gateway client and FiServ/MuleSoft clients, and installs client certificates
(`AUWEBAPPMOUsr.pfx` / `AUWEBAPPINTUsr.pfx`) depending on environment.

---

## 13. Logging, screenshots, traces, Azure DevOps

| Concern | Implementation |
|---|---|
| Per-test structured log | `MultiTargetLogger` → NLog CSV, plus supplemental `AutoPay`/`Payments`/`Outages` logs with typed helpers (`PaymentInfo`, `ScheduledPaymentInfo`) |
| xUnit output | `LogToXUnit` → `ITestOutputHelper`; JSON-serialises block inputs/outputs; skips `IWebDriver` |
| Automatic input/output capture | Framework calls `TestBlockInput` / `TestBlockOutput` around every block — you get the data that flowed through the test for free |
| Block attribution | Framework sets `Log.CurrentTestBlock` before each block |
| Screenshots | `ScreenshotUtilities` + `DriverHandler.SetScreenshotLocation(...).TakeScreenshot()`; `TakeScreenshot` block zooms to 0.7 for full-page capture, restores to 1.0, asserts the restore worked |
| Screenshot accumulation | `ScreenshotModel.ScreenshotDetails` — any block can queue an image; one block uploads them all |
| Playwright traces | `PlaywrightFactory` starts tracing with `Screenshots/Snapshots/Sources = true`; `StopPlaywrightTrace` (async finally block) writes `traces/{TestMethodName}_{yyyy-MM-dd.HH-mm-ss}.zip` |
| AzDO attachments | `AzureDevopsUtilities.UploadTestResultAttachment(...)` from `TakeScreenshot` / `UploadCSVLoggerFile` |
| Test-case linkage | `.AddTestCaseId(nnnnnn)` ties automation to the AzDO test plan |
| NLog config | `NLog.config`, `autoReload="true"`, `throwExceptions="false"` — logging never fails a test |

**CI (`azure-pipelines.yml`):** `trigger: none` + nightly cron `30 08 * * *` (12:30 am PST).
Stage 1 builds and publishes binaries to a file share (`\\c01m605\...`). Stage 2 runs on the
`MyAvista - UI Automation` pool, 400-minute timeout, decrypts secrets into pipeline variables, then
`VSTest@2` with `testSelector: testPlan` — **the test plan/suite/configuration selects which tests run**,
with `uiTests: true` and `publishRunAttachments: true`. A commented-out alternative shows
`testSelector: testAssemblies` with `testFiltercriteria: 'FullyQualifiedName~PaymentTests'`.

> Interview point: the *test plan* is the source of truth for scheduling, and
> `TestEnvironment: "FromTestRun"` lets the run's configuration pick the environment. QA can retarget
> a nightly run without touching code.

---

## 14. Design patterns used

| Pattern | Where | Note |
|---|---|---|
| **Builder (fluent)** | `TestBuilder` | Immutable-ish accumulate-then-`Build()`; the test *is* the build script |
| **Pipeline / Chain of steps** | `TestCase.TestBlocks` | Ordered, fail-fast, type-piped |
| **Command** | every test block | A class = one parameterised, reusable action with a uniform `Execute` |
| **Dependency Injection (constructor + property + method injection)** | `IServiceCollection` + `ConstructorParams` / `PropertyParams` / `ExecuteParams` | Method injection via `Execute` params is the unusual, powerful bit |
| **Service Locator (bounded)** | `ActivateObject`, `PlaywrightFactory` pulling `TestCase` from the provider | Confined to the framework internals |
| **Abstract Factory / factory delegate** | `WebDriverFactory`, `SelenateFactory`, `PlaywrightFactory`, `AppInfoSettingsFactory` (all `Func<IServiceProvider, T>`) | Enables **lazy** browser creation |
| **Facade** | `MyAvistaHarness`, `Harness` | One object → the whole app's UI surface |
| **Page Object** | `Harness/MyAvista/Frontend/UI/**` | But locator-descriptors, not resolved elements |
| **Lazy proxy / deferred evaluation** | `ElementHandler` | Locator captured; resolution deferred to call time |
| **Decorator / Wrapper** | Selenate over `IWebDriver`; `WebService` over `IRestClient` | Adds retry + logging without hiding the original (`WrappedDriver`) |
| **Template Method** | `Page`, `BasePage`, `BaseRow`, `WebService`, `TestBlock`, `SeleniumTestBlock`, `PlaywrightTestBlock` | Shared plumbing in the base, specifics in the leaf |
| **Composite / row wrapper** | `BaseRow` + `GetData<T>` | Row-scoped child locators |
| **Strategy** | `IQueryFilter` (+ `FilterOutRolledUpIncidents`), swappable `ITestCaseLogger` | Injected behaviour |
| **Adapter** | `LogToXUnit` (framework logger → xUnit sink), `MultiTargetLogger` (→ NLog) | |
| **Observer-ish hooks** | `TestBlockInput` / `TestBlockOutput` / `CurrentTestBlock` | Engine notifies the logger at fixed lifecycle points |
| **Extension Object / DSL** | `TestBuilderExtensions` | Domain vocabulary on top of the generic builder |
| **Fixture / shared context** | `[CollectionDefinition("Data Collection")]` + `ICollectionFixture<QueryUtilitiesFixture>` | Expensive resources once per run |
| **Dispose pattern** | `PlaywrightFactory.Dispose(bool)`, `QueryUtilitiesFixture : IDisposable` | Playwright needs a specific disposal order — documented in the code |
| **Repository / DAO** | `Harness/**/DB/Queries/*.cs` | Named business queries, not SQL in tests |
| **Specification** | `Query` + fluent clauses | Describe the data you need, don't hardcode it |
| **Null Object / safe cast** | `MultiTargetLog => Log as MultiTargetLogger` | Explicit comment: returns null instead of throwing |
| **Convention over configuration** | `FindExecuteMethod` finds `Execute` by name | No interface ceremony per block |
| **Compiler-assisted metadata** | `[CallerMemberName]` on the `TestBuilder` ctor | Free test-method name |

### Principles on display

- **SRP at the block level** — 890 blocks, each one verb. That is what makes them composable.
- **Open/Closed** — new test = new *composition*, usually zero new production-test code.
- **DIP** — tests depend on abstractions (`AppInfoSettings`, `IWebDriver`, `IQueryFilter`), and the
  concrete choice is a registration detail.
- **Separation of "what" (Tests) from "how" (Blocks) from "where" (Harness) from "with what" (Selenate/Playwright).**
- **Declarative over imperative** — the test method has no control flow at all.

---

## 15. Concepts glossary

| Term | Meaning here |
|---|---|
| **Test block** | A class with one `Execute` method = one reusable test step (890 of them) |
| **Finally block** | A block registered with `AddFinallyBlock` — always runs, even on failure |
| **Block output** | `Dictionary<Type, object>` on the `TestCase`; each block's return value, keyed by runtime type |
| **Argument override** | Literal value passed to `AddTestBlock<T>(value)`; wins over output and DI for its type |
| **Handler** | Selenate's lazy locator descriptor (`ElementHandler` / `ElementsHandler` / `DriverHandler`) |
| **Harness** | The app-knowledge layer: page objects, REST controllers, DB queries, service clients |
| **Facade harness** | `MyAvistaHarness` / `Harness` — property-per-page entry point |
| **AppInfo** | Typed, per-environment configuration POCOs |
| **TurboQuery** | Internal service that finds accounts matching a declarative `Query` |
| **Collection fixture** | xUnit-shared `QueryUtilitiesFixture` (clients/certs), once per run |
| **Test case ID** | Azure DevOps work-item ID linking automation ↔ test plan |
| **Trace** | Playwright `.zip` with screenshots, DOM snapshots and sources — replayable failure evidence |
| **Supplemental log** | Domain-specific NLog target (`Payments`, `AutoPay`, `Outages`) for audit trails |

---

## 16. Advantages over a traditional Selenium setup

The comparison isn't hypothetical: `Selenium/.../Pages/` + `Components/` contain the traditional
implementation, fully commented out. Here's the actual before/after.

### Before — the fossil in this repo

```csharp
//public class BasePage {
//    public Browser Browser;
//    public AccountInfo AccountInfo => new AccountInfo(Browser);
//    public NavigationBar NavigationBar => new NavigationBar(Browser);
//    public WebDriverWait Wait => new WebDriverWait(Browser, TimeSpan.FromSeconds(20));
//}
//public class NavigationBar {
//    public IWebElement SignInLink => Browser.FindElement(By.CssSelector("div[data-set='signin']>a.site-signin"));
//    public bool OpenSearchBox() {
//        this.SearchElement.Click();
//        System.Threading.Thread.Sleep(1000);      // ← the smell
//        return SearchBox.Displayed;
//    }
//}
```

`IWebElement` properties (stale-prone), a hand-rolled `Browser` wrapper, a `WebDriverWait` per page, and
`Thread.Sleep(1000)` in the middle of a component method.

### After — what replaced it

```csharp
public class SignInPage {
    public ElementHandler EmailAddress => new ElementHandler(_Driver, By.Id("sign-in-email-field"));
    public ElementHandler SubmitButton => new ElementHandler(_Driver, By.CssSelector("button[ng-click='login()']"));
}
// block:
MyAvista.SignIn.EmailAddress.SendKeys(creds.Email);      // retries NoSuchElement, InvalidElementState,
MyAvista.SignIn.SubmitButton.Click();                    // Stale, NotInteractable, ClickIntercepted — 15s
```

### The comparison table

| Dimension | Traditional Selenium + POM | This framework |
|---|---|---|
| **Waiting** | Manual `WebDriverWait` per call, or `Thread.Sleep`; easy to forget | Built into every handler operation: 15s / 100ms poll, per-operation ignore-list. Sleeps are *unnecessary* |
| **Stale elements** | Recurring `StaleElementReferenceException`; papered over with retry helpers | Structurally avoided — the element is re-located at each poll |
| **Click intercepted** | JS-executor click hack or scroll-into-view dance | `ElementClickIntercepted` is retried for `Click()` only |
| **Test structure** | Procedural methods; helpers extracted ad hoc; copy-paste creep | Declared pipeline of typed steps; 890 blocks → 722 tests |
| **Reuse granularity** | Page methods (coarse) | Verb-level blocks (fine); `SignIn` reused by hundreds of tests |
| **Wiring data between steps** | Local variables, or fields on a base test, or a static context bag | Type-keyed `BlockOutput` — zero wiring code |
| **Setup/teardown** | `[SetUp]`/`[TearDown]`/`IDisposable`; awkward when it depends on runtime data | `AddFinallyBlock<T>()` — teardown is a normal block, gets injected the data setup produced |
| **Teardown failures** | Usually swallowed → silent data leaks | `ThrowOnFinallyBlockException` defaults to `true`; aggregated with the test failure |
| **Failure diagnosis** | "NullReferenceException at line 47" | Log names the failing block, plus JSON of every block's inputs and outputs, plus screenshot + trace |
| **Broken test detection** | At runtime, mid-browser-session | At `Build()` — dependency graph validated **before** the browser starts |
| **Browser cost on setup failure** | Browser already open, then teardown | Factory delegates → browser launches only when a block needs it |
| **Config/environments** | `App.config` reads scattered through tests | `AppInfoSettings` injected; 14 env JSONs; env-var + AzDO test-run override |
| **Test data** | Hardcoded accounts that rot | Declarative `Query` → TurboQuery finds one; membership created then deleted |
| **Cross-layer verification** | UI-only, usually | Same pipeline mixes UI + REST + Oracle blocks |
| **Object lifetime/isolation** | Manual driver creation and disposal | One DI scope per test case; scope disposal tears everything down |
| **Parameterisation** | `[TestCase]`/`[Theory]` explosion | `AddTestBlock<T>(arg)` per-step override; or compose a different pipeline |
| **Adopting a new browser stack** | Rewrite the framework | Added `PlaywrightTestBlock` + async blocks; both stacks run in the same pipeline |
| **Logging** | `Console.WriteLine` / manual logger calls | Engine-driven; swappable `ITestCaseLogger`; reaches into the HTTP layer |

### The four arguments I'd actually lead with

1. **Composition beats inheritance for test reuse.** Traditional POM suites reuse *pages*; this reuses
   *steps*. 890 blocks composing into 722 tests means a new test is usually pure composition — the
   marginal cost of test #723 is a few lines, and a bug fix in `SignIn` fixes hundreds of tests at once.
2. **Flake is designed out, not retried away.** Not "we added a retry attribute" — the *unit of retry is
   the individual interaction*, with an exception set chosen per operation. No `Thread.Sleep` anywhere in
   the live code, and no whole-test reruns masking real defects.
3. **Errors move left.** A mis-ordered or under-provisioned pipeline fails at `Build()`, before a browser
   exists. Traditional suites discover the same mistake as a `NullReferenceException` minutes in.
4. **Failures come with evidence by construction.** Because the engine mediates every step, it logs the
   block name, JSON inputs and outputs, screenshots and a Playwright trace — without any block asking
   for it. Triage becomes reading a log, not re-running locally and hoping.

---

## 17. Honest trade-offs and weaknesses

Being able to critique your own framework is the difference between "I used it" and "I understand it."

| Trade-off | Detail | Mitigation used here |
|---|---|---|
| **Type-as-key is a real constraint** | Two `string` inputs in one pipeline are ambiguous; primitives don't work well | Purpose-built model types (`ReturnModel`, `AlwaysOnModel`, `ScreenshotModel`, `EligibleCheckModel`) |
| **Reflection-based indirection** | Ctrl-click on `AddTestBlock<SignIn>()` doesn't show you the dataflow; the "call graph" is implicit | `Build()` validation, plus input/output logging making runtime dataflow visible |
| **Learning curve** | A new engineer must learn blocks, DI, output chaining before writing test #1 | Extension-method DSL (`AddMyAvistaHarness()`) hides most of it |
| **Debugging through `MethodBase.Invoke`** | Stack traces pass through the engine; the framework wraps block exceptions | Block name is in the log line immediately before the failure |
| **Block explosion** | 890 files; discovery and duplicate-block risk is real (`TakeScreenshot` **and** `TakeScreenshotNew`, `CallValidateAccountByPhoneAndVerifySuccess` in two folders) | Strict folder-by-domain/channel convention |
| **Shared mutable model objects** | `ScreenshotModel` written by many blocks — order-dependent | Acceptable because a test case is single-threaded by construction |
| **No parallelism within a collection** | Everything is in `"Data Collection"`, so xUnit serialises it | Deliberate: shared CCB data. Cost is a 400-minute CI timeout |
| **Dual browser stack right now** | Selenium **and** Playwright live in the same test, browsers launch for both in `AddMyAvistaHarness()` | Temporary; commented `//` properties in `Harness.cs` track migration |
| **Playwright sync-over-async bridging** | `Task.Run(...).Wait()` / `.GetAwaiter().GetResult()` in `PlaywrightFactory` | The `AddAsyncTestBlock` path in 2.1.0 is the real fix; the factory is the documented "hopefully temporary work around" |
| **`net48` target** | Blocks modern .NET, forces `Microsoft.Bcl.*` shims, LangVersion split (8 vs 12 between the two projects) | Constrained by Sitecore dependencies |
| **Framework is a dependency you don't own** | `IntelliTect.TestTools.TestFramework 2.0.0-beta-8` — a **beta** in the older project | PWR moved to 2.1.0 |
| **Random data selection** | `GetAccountFromTurboQuery` picks a random account, with a `// TEMPORARY CHANGE` comment about repeats | Known issue, flagged in code |
| **`Random r = new Random()` per call** | Time-seeded; can repeat in tight loops | Minor |
| **`accts[r.Next(0, accts.Length - 1)]`** | `Random.Next(min,max)` is exclusive of `max`, so the last account is never selected | Worth fixing to `accts.Length` |

---

## 18. The Playwright migration

The two projects are the same suite at two points in time:

| | `Selenium/Avista.Web.IntegrationTests` | `PWR/Avista.Web-2.IntegrationTests` |
|---|---|---|
| TestFramework | 2.0.0-beta-8 | **2.1.0** (adds async blocks) |
| LangVersion | 8.0 | **12.0** (collection expressions, primary constructors in `BaseRow`) |
| Playwright | — | **Microsoft.Playwright 1.59.0** |
| UI base classes | `Page` (IWebDriver) | `Page` **and** `BasePage` (IPage) |
| Harness facade | `MyAvistaHarness` | `MyAvistaHarness` + `Harness` (Playwright) |
| Block base | `TestBlock`, `SeleniumTestBlock` | + `PlaywrightTestBlock` |
| Tracing | screenshots only | + Playwright traces |

**How the migration is being done — page by page, inside a live suite:**

1. Add a Playwright page object (`AlwaysOnPage : BasePage` with `ILocator` properties).
2. Add the property to the Playwright `Harness` facade; **comment out** the Selenium one in
   `MyAvistaHarness` (and vice-versa). The commented lines in `Harness.cs`/`MyAvistaHarness.cs` are a
   literal migration checklist: `FindAccount`, `MakePayment`, `AlwaysOn` are done; ~45 remain.
3. Rewrite the blocks as `PlaywrightTestBlock` with `async Task Execute(...)`.
4. Change `.AddTestBlock<T>()` → `.AddAsyncTestBlock<T>()` in the test.
5. `AddMyAvistaHarness()` registers **both** `IWebDriver` and `IPage`, so a half-migrated test works.

**Why this is possible at all:** the framework never depended on Selenium. `TestBuilder`/`TestCase` know
only about types, DI and `Execute` methods. The browser is one registered dependency among many. That's
the strongest possible evidence that the layering is real.

**What Playwright brings that Selenate was emulating:** auto-waiting is native; `Assertions.Expect(...)`
gives retrying web-first assertions (`Assertions.SetDefaultExpectTimeout(15000)` — matching Selenate's
15s, set in `PlaywrightFactory`); `GetByRole`/`GetByLabel`/`GetByText` give accessibility-first selectors
instead of brittle CSS/XPath; and tracing replaces bespoke screenshot plumbing.

---

## 19. Recipe: add a new test from scratch

**Goal:** verify a logged-in user sees a "Paperless Billing" toggle.

**Step 1 — check for existing blocks first.** `GetAccountFromTurboQuery`, `PopulateAccount`,
`CreateMembership`, `NavigateToSignIn`, `SignIn`, `DeleteMembership` all exist. You likely need only the
verification step.

**Step 2 — page object** (`Harness/MyAvista/Frontend/UI/<Feature>/PaperlessBillingPage.cs`):

```csharp
public class PaperlessBillingPage : BasePage           // Playwright — preferred for new work
{
    public PaperlessBillingPage(IPage page) : base(page) { }
    public ILocator Header  => Page.GetByRole(AriaRole.Heading, new() { Name = "Paperless Billing" });
    public ILocator Toggle  => Page.GetByLabel("Paperless billing");
}
```

**Step 3 — register it on the facade** (`UI/Harness.cs`):

```csharp
public PaperlessBillingPage PaperlessBilling => new PaperlessBillingPage(Page);
```

**Step 4 — the block** (`TestBlocks/MyAvista/PaperlessBilling/UI/VerifyPaperlessToggle.cs`):

```csharp
public class VerifyPaperlessToggle : PlaywrightTestBlock
{
    public async Task Execute(AppInfoSettings info)
    {
        await Page.GotoAsync($"{info.MyAvista.BaseUrl}/your-account/paperless-billing");
        await Expect(MyAvista.PaperlessBilling.Header).ToBeVisibleAsync();
        await Expect(MyAvista.PaperlessBilling.Toggle).ToBeEnabledAsync();
    }
}
```

**Step 5 — the test** (`Tests/PaperlessBilling/PaperlessBillingUiTests.cs`):

```csharp
public class PaperlessBillingUiTests : BaseTest
{
    public PaperlessBillingUiTests(ITestOutputHelper output, QueryUtilitiesFixture fixture)
        : base(output, fixture) { }

    [Fact]
    // Associated AzureDevOps Test Case ID: <id>
    public void PaperlessBillingToggleIsAvailable()
    {
        Query query = new Query()
            .HasServiceAgreementIn(SaStatus.Active, SaType.ResElecWa)
            .HasPersonAndPhone(Relationship.MAIN, PhoneType.PRIMARY);

        new TestBuilder()
            .AddCSVLogger()
            .AddTestCaseId(0)                                     // real AzDO id
            .AddDependencyService<AppInfoSettings>(AppInfoFactory.AppInfo)
            .AddTurboQueryDependencies(Fixture, query)
            .AddMyAvistaHarness()
            .AddMembershipDependencies(Fixture, AppInfoFactory)
            .AddTestBlock<TestBlocks.CCB.DB.GetAccountFromTurboQuery>()
            .AddTestBlock<TestBlocks.CCB.DB.PopulateAccount>()
            .AddTestBlock<TestBlocks.MyAvista.Setup.CreateMembership>()
            .AddAsyncTestBlock<TestBlocks.MyAvista.Login.UI.NavigateToSignIn>()
            .AddAsyncTestBlock<TestBlocks.MyAvista.Login.UI.SignIn>()
            .AddAsyncTestBlock<TestBlocks.MyAvista.PaperlessBilling.UI.VerifyPaperlessToggle>()
            .AddFinallyBlock<TestBlocks.MyAvista.Teardown.DeleteMembership>()
            .AddFinallyBlock<TestBlocks.UploadCSVLoggerFile>()
            .Build().Execute();
    }
}
```

**Step 6 — add the AzDO test case to the plan/suite** so the nightly `VSTest@2` `testPlan` selector
picks it up.

**Checklist for review:** no `Assert` in the test method · no `Thread.Sleep` anywhere · a `[finally]`
block for anything you created · every input declared as an `Execute` parameter (never a field, never a
static) · new shared data is its own type, not a bare `string`/`bool`.

---

## 20. Gotchas that bite people

1. **Two same-typed values in one pipeline collide.** `BlockOutput` is keyed by type and last-writer-wins.
   Two blocks returning `string` → the second silently overwrites the first. Make a type.
2. **Block order is the dependency order.** Move `SignIn` before `CreateMembership` and `Build()` fails —
   read the validation message; it names the unsatisfied type.
3. **Return type is the *runtime* type.** A block declared `object Execute()` returning an `Account`
   registers under `Account`. Fine, but confusing; declare the concrete return type.
4. **`void` blocks publish nothing.** If a later block needs the artifact, return it.
5. **Finally blocks need their inputs too.** `DeleteMembership(creds, member, acct)` only works because
   earlier blocks published `MyAvistaCredentials`/`Account`. If the test fails *before* `CreateMembership`,
   the finally block can't resolve its arguments and will itself error — expected, and visible in the log.
6. **Teardown failures fail the test** (`ThrowOnFinallyBlockException = true`). Look for an
   `AggregateException` — the *first* inner exception is the real test failure.
7. **`AddDependencyInstance(model)` shares one object.** Mutations by block 3 are visible to block 7.
   That's the feature; just don't be surprised.
8. **Timeouts are per handler call, not global.** Slow element → `.SetTimeoutSeconds(60)` at the call
   site, not a global bump.
9. **`WaitForNotDisplayed()` deliberately doesn't ignore `NoSuchElement`.** Don't "fix" that.
10. **Don't cache `GetWebElement()` results.** That reintroduces staleness — the whole point is to
    re-locate each time.
11. **`AppInfoSettings` is cached in a `static`.** One environment per test-run process.
12. **Environment precedence:** `TEST_ENVIRONMENT` / `AvistaEnvironment` env vars **override**
    `envsettings.json`. Locally-edited JSON being ignored on the agent is usually this.
13. **`Playwright` disposal order matters** — context → browser → playwright. That's why
    `PlaywrightFactory` is registered as an *instance* (`AddDependencyInstance(pwFactory)`) so DI disposes
    it correctly; the code says so explicitly.
14. **The `Selenium/**/Pages` and `Components` folders are dead.** Don't add to them, don't "revive" them.
15. **`Tests\Billing History\**` is excluded from compilation** in both `.csproj` files — code there
    doesn't build.

### Added after reading the library source

16. **A block returning `null` publishes nothing** — `TryRunBlock` guards with `if (output is not null)`.
    Downstream it's indistinguishable from `void`, so the next consumer fails with "Unable to find execute
    method argument: {T}". If a block can return null, make the next block tolerate its absence instead.
17. **Every public *writable* property on a block is a hard dependency.** `TrySetBlockProperties` fails
    the whole block if any one can't be resolved — even one `Execute` never reads. Adding a convenience
    `public string Foo { get; set; }` to a block means every test using it now needs a registered `string`.
    Use get-only for computed properties (as `MultiTargetLog` does).
18. **Public *fields* are never injected, and nothing warns you.** `GatherDependencies` only looks at
    constructor params, writable properties and `Execute` params. `public MyDep Dep;` stays null.
19. **A block may have at most one public constructor**, and zero is preferred. More than one throws at
    `Build()`. Avista uses no constructors on blocks at all — prefer `Execute` params.
20. **Exactly one method named `Execute`** (case-insensitive), counting inherited ones. Putting an
    `Execute` on a block base class plus one on the derived block is a hard error.
21. **Two arguments of the same type to one block is a validation error** —
    `AddTestBlock<T>("a", "b")` collides on `Dictionary<Type, object>` and fails `Build()` with
    "Multiple execute argument overrides of the same type are not allowed".
22. **Block output shadows the container.** `ActivateObject` checks `BlockOutput` *before* DI, so if you
    register an `Account` *and* a block returns an `Account`, later blocks get the block's one.
23. **Only first-level dependencies are validated.** A registered type whose *own* constructor throws
    passes `Build()` and fails at run time as "Error attempting to activate …". Two different messages,
    two different meanings: "Unable to find" = not registered; "Error attempting to activate" = registered
    but broken.
24. **A `TestCase` is single-use.** `Execute()` never resets `BlockOutput` or the exception fields, so
    calling it twice is unsound. Build one per test method.
25. **`GetElementHandlers()` costs a full timeout to terminate** — it probes one index past the last
    element. Always bound it with `.Take(n)` or shorten the timeout first.
26. **`ElementHandler.Text()` does not wait for non-empty text.** `""` is a successful result for
    `wait.Until`, so a rendered-but-unpopulated element returns immediately. Use
    `ElementsHandler.ContainsText(x)` when you need the value to *appear*.
27. **A bare `element.WaitForDisplayed();` is a silent no-op.** The `WaitFor*` family returns `bool`
    instead of throwing — always wrap it in an `Assert` with a message. Worth a code-review rule.
28. **`WebDriverFactory` maximises every window and sets a 2-minute page-load timeout.** Both are easy to
    forget when a responsive test misbehaves or a slow page seems to hang far past 15 seconds.

---

## 21. Cheat sheets

### `TestBuilder`

```csharp
new TestBuilder()                                        // [CallerMemberName] → TestMethodName
  .AddTestCaseName("...")  .AddTestCaseId(123456)
  .AddLogger<MultiTargetLogger>()  /  .RemoveLogger()
  .AddDependencyInstance(obj)  .AddDependencyInstance<IFoo>(obj)
  .AddDependencyService<Foo>()  .AddDependencyService<IFoo, Foo>()
  .AddDependencyService<IWebDriver>(sp => driverFactory(sp))     // lazy!
  .AddTestBlock<MyBlock>()  .AddTestBlock<MyBlock>("override", 42)
  .AddAsyncTestBlock<MyAsyncBlock>()                             // 2.1.0+
  .AddFinallyBlock<Cleanup>()  .AddAsyncFinallyBlock<AsyncCleanup>()
  .Build().Execute();                                            // or .ExecuteTestCase()
```

### Repo-specific extensions (`Utilities/TestBuilderExtensions.cs`)

```csharp
.AddMyAvistaHarness(returnModel?, screenshotModel?)   // IWebDriver + IPage + both harnesses + DriverHandler
                                                      // + models + async trace-stop finally block
.AddCSVLogger()                                       // MultiTargetLogger (NLog CSV)
.AddXunitLogger(XUnitOutput)                          // LogToXUnit
.AddTurboQueryDependencies(Fixture, query)            // Query + TurboQuery
.AddTurboQueryDependencies<TFilter>(Fixture, query)   // + IQueryFilter → TFilter
.AddTurboQueryDependencies(Fixture, List<Query>)
.AddMembershipDependencies(Fixture, AppInfoFactory)   // client cert (MOD vs INT) + Membership
.AddOutageDependencies(Fixture, AppInfoFactory)       // ManageOutages
.AddManageWalletDependencies(Fixture, AppInfoFactory) // TLS1.2 + MuleSoft FiServ + ManageWallet
```

### Selenate

```csharp
// construction
IWebDriver d = new WebDriverFactory(BrowserType.Chrome).GetDriver();   // Chrome|HeadlessChrome|Firefox|Edge
var driver   = new DriverHandler(d);
var el       = new ElementHandler(d, By.Id("x"));
var els      = new ElementsHandler(d, By.CssSelector(".row"));

// defaults: Timeout 15s, PollingInterval 100ms
el.SetTimeoutSeconds(60).SetPollingIntervalMilliseconds(250)
  .SetSearchContext(parent).IgnoreAllWebdriverExceptions(true);

// driver-level
driver.NavigateToPage(new Uri(url));   driver.GetWindowTitle();
driver.SwitchToWindow(title);          driver.SwitchToAlert();
driver.SwitchToIFrame(By.Id("outer"), By.Id("inner"));
driver.SetScreenshotLocation(fileInfo).TakeScreenshot();
driver.WrappedDriver                   // raw Selenium escape hatch (CDP, INetwork, SelectElement…)

// element actions (all retry — see the ignored-exception table)
el.Click();  el.SendKeys("t");  el.Clear();  el.Text();  el.GetAttribute("value");
el.WaitForDisplayed();  el.WaitForNotDisplayed();  el.WaitForEnabled();  el.WaitForDisabled();
el.GetWebElement();     // raw IWebElement — do NOT cache
el.FindElement(By…) / el.FindElements(By…)   // scoped child handlers

// collections
els.ContainsText("abc");
foreach (ElementHandler row in els.SetTimeoutSeconds(3).GetElementHandlers()) { … }  // CSS/XPath only
var twelve = els.GetElementHandlers().Take(12).ToList();   // bound it — the dead probe costs a full timeout
els.GetSingleWebElement(e => e.Text.Contains("x"));
els.GetAllWebElements(e => e.Displayed);
```

### Playwright side

```csharp
public ILocator Header => Page.GetByRole(AriaRole.Heading, new() { Name = "Always On Calculator" });
await Page.GotoAsync(url);
await Expect(locator).ToBeVisibleAsync();      // retrying, 15s default (set in PlaywrightFactory)
await Expect(locator).ToBeEnabledAsync();
await row.QuantityInput.FillAsync("2");
List<DevicesListRow> rows = await MyAvista.AlwaysOn.GetDeviceRowsAsync();   // BasePage.GetData<T>
```

### Selenate ignored-exception table (memorise the first two rows)

| Op | Retried exceptions |
|---|---|
| `Click` | NoSuchElement, InvalidElementState, ElementNotInteractable, StaleElementReference, **ElementClickIntercepted** |
| `SendKeys` | NoSuchElement, InvalidElementState, StaleElementReference, ElementNotInteractable |
| `Clear`, `GetAttribute` | NoSuchElement, InvalidElementState, StaleElementReference |
| `Text` | NoSuchElement, InvalidElementState, ElementNotInteractable, StaleElementReference |
| `GetWebElement`, `WaitForDisplayed`, `WaitForEnabled`, `WaitForDisabled` | NoSuchElement, StaleElementReference |
| `WaitForNotDisplayed` | StaleElementReference **only** |
| `FindElement(s)`, `ContainsText` | NoSuchElement |
| `SwitchToAlert` | NoAlertPresent, UnhandledAlert |
| `SwitchToWindow` | NoSuchWindow |
| `SwitchToIFrame` | NoSuchFrame, InvalidOperation, StaleElementReference, NotFound |

---

## 22. Interview Q&A

**Q1. Describe the framework in two sentences.**
A DI-driven, composable integration test framework: tests are declared as pipelines of small reusable
"test blocks" via a fluent `TestBuilder`, and the framework resolves each block from a
`Microsoft.Extensions.DependencyInjection` container, injects its declared inputs, runs it, and pipes its
return value to later blocks keyed by type. The browser layer is Selenate — a Selenium wrapper whose lazy
element handlers retry every interaction inside a `DefaultWait`, which removes the two classic sources of
flake (sleeps and stale elements).

**Q2. How does data get from one step to the next?**
`TestCase` holds `BlockOutput`, a `Dictionary<Type, object>`. After each block, the engine does
`BlockOutput.Remove(result.GetType()); BlockOutput.Add(result.GetType(), result);`. Before each block, it
builds the argument list for `Execute` by checking, per parameter type: the block's explicit argument
overrides, then `BlockOutput`, then the DI scope. So `GetAccountFromTurboQuery` returning `Account` is
what satisfies `PopulateAccount(AppInfoSettings, Account)` — with no wiring code.

**Q3. How does the framework know what a block needs?**
Convention over configuration. `TestBuilder.FindExecuteMethod(Type)` reflects for a method named
`Execute`; its parameter list *is* the dependency contract. There are also `ConstructorParams` and
`PropertyParams` channels — the latter is how `SeleniumTestBlock.MyAvista`/`.Driver` and `TestBlock.Log`
get set without appearing in every signature.

**Q4. What happens if you order the blocks wrongly?**
`Build()` fails before execution. It walks each block, gathers the transitive dependency types, and
verifies each is satisfiable by the container or an earlier block's return type, accumulating problems in
`ValidationExceptions`. That's a pre-flight check — no browser is launched.

**Q5. Walk me through `TestCase.Execute()`.**
Build the provider → create **one scope for the whole test case** → resolve the logger → for each test
block: `TryGetBlock` → `TrySetBlockProperties` → `TryGetExecuteArguments` → `TryRunBlock`, stopping at the
first failure and recording `TestBlockException` → then always run the finally blocks through the same
four steps → set `Passed` → dispose scope and provider → throw. Throw policy: `TestCaseException` for a
plain failure; `AggregateException` (test exception inserted first) if finally blocks also failed;
`AggregateException` alone if only teardown failed.

**Q6. Why one DI scope per test case?**
So `IWebDriver`, `IPage`, the harness and `DriverHandler` behave as per-test singletons — every block
shares one browser — while different tests are fully isolated. Disposing the scope at the end tears down
the browser and HTTP clients deterministically.

**Q7. When does the browser actually launch?**
On first resolution, because `IWebDriver` is registered as a factory delegate
(`AddDependencyService<IWebDriver>(sp => …)`), not an instance. Data-setup blocks that hit only the DB
and APIs run with no browser open. If setup fails, you never paid for a browser.

**Q8. How is teardown handled, and why is it better than `[TearDown]`?**
`AddFinallyBlock<T>()`. A finally block is an ordinary block, so it gets **injected the artifacts setup
produced** — `DeleteMembership(MyAvistaCredentials, Membership, Account)` works because earlier blocks
published those types. With `[TearDown]` you'd stash them in fields or a static context. And because
`ThrowOnFinallyBlockException` defaults to `true`, a failed cleanup can't silently leak test data.

**Q9. How does Selenate eliminate `StaleElementReferenceException`?**
Page objects expose `ElementHandler` (driver + `By` + timeout + polling interval), not `IWebElement`.
Nothing is resolved until you act. Each action runs inside a `DefaultWait<IWebDriver>` that re-locates the
element every poll and ignores `StaleElementReferenceException`, so a DOM re-render just means the next
poll succeeds. Traditional POM properties resolve at property-access time and hold a reference that goes
stale.

**Q10. Why per-operation ignored exceptions instead of one global list?**
Because the right retry set depends on the operation. `Click()` retries
`ElementClickIntercepted` (overlay/spinner); `SendKeys` doesn't need that but does need
`ElementNotInteractable`. Most importantly, `WaitForNotDisplayed()` must **not** ignore
`NoSuchElementException` — absence *is* the success condition. A blanket ignore-list can't express a
negative wait.

**Q11. What are the default timeouts?**
`HandlerBase` sets `Timeout = 15s` and `PollingInterval = 100ms` (I confirmed this by decoding the
constructor's IL constants). Overridable per call via the chainable
`SetTimeoutSeconds` / `SetPollingIntervalMilliseconds`. On the Playwright side,
`Assertions.SetDefaultExpectTimeout(15000)` in `PlaywrightFactory` keeps the two stacks consistent.

**Q12. How do you parameterise a test? Why no `[Theory]`?**
`AddTestBlock<T>(args)` stores the args as per-type overrides in that block's `ExecuteArgumentOverrides`,
which beat both block output and the container. `VerifyRngEnrollPageUI` is registered six times with
different `string` scenario names. The suite has 722 `[Fact]` and zero `[Theory]` — variation is expressed
as different compositions rather than different inputs to one method.

**Q13. How do you handle test data?**
Declaratively. A `Query` describes the account (`HasServiceAgreementIn(Active, ResElecWa)`,
`DoesNotHaveSeverence(Active)`, `PersonHasOneAccountWithoutCotenants()`); `TurboQuery`, an internal REST
service, returns matching account IDs; a block picks one and `PopulateAccount` hydrates it from Oracle.
Then the pipeline *creates* the state it needs (`CreateMembership`) and removes it in a finally block.
No hardcoded account numbers to rot.

**Q14. How is configuration handled across environments?**
`AppInfoSettingsFactory` reads `envsettings.json`, lets `TEST_ENVIRONMENT`/`AvistaEnvironment` override
it, and — when set to `"FromTestRun"` — queries Azure DevOps for the current run's configuration name and
uses that. It then loads `appinfosettings.{ENV}.json` into typed POCOs, which are injected as
`AppInfoSettings`. Fourteen environments; secrets come from pipeline variables, never from the JSON.

**Q15. Where do assertions live, and why?**
In blocks, never in test methods. The test method declares composition only. That way an assertion is
reused with the step it belongs to, and because the engine already logs `CurrentTestBlock`, a failure
identifies itself. Every assertion carries a message ("Assert Failed : Sign in button is not enabled.").

**Q16. How do you debug a nightly failure you can't reproduce?**
The log names the failing block, and the engine's `TestBlockInput`/`TestBlockOutput` hooks have already
JSON-serialised what flowed into and out of every prior block — so you can see which account was used.
Add the screenshot (`TakeScreenshot`, uploaded to the AzDO test result) and, for Playwright tests, the
trace zip with screenshots, DOM snapshots and sources. That's usually enough without reproducing.

**Q17. What are this framework's weaknesses?**
Type-as-key means primitives are ambiguous, so you invent model types. Reflection-based indirection makes
the dataflow invisible to "find usages". The learning curve is real before test #1. 890 block files means
discovery problems and some duplication (`TakeScreenshot` vs `TakeScreenshotNew`). Everything is in one
xUnit collection, so nothing runs in parallel (a 400-minute CI timeout). And it's `net48` with a
sync-over-async Playwright factory during the migration. At the library level: only *first-level*
dependencies are validated at build time, every writable property on a block is a hard dependency even if
`Execute` never reads it, and a `TestCase` isn't re-entrant — `Execute()` never resets `BlockOutput` or the
exception fields, and `Passed` has a public setter.

**Q18. How did you migrate to Playwright without rewriting the framework?**
The framework never knew about Selenium — the browser is just a registered dependency. We added a
`PlaywrightTestBlock` base (exposing `IPage` and `Assertions.Expect`), a `BasePage` for Playwright page
objects, and upgraded to TestFramework 2.1.0 for `AddAsyncTestBlock`/`AddAsyncFinallyBlock`.
`AddMyAvistaHarness()` registers both `IWebDriver` and `IPage`, so a single test can mix Selenium and
Playwright blocks while pages are ported one at a time. The commented-out properties in
`MyAvistaHarness`/`Harness` are the migration checklist.

The upgrade wasn't cosmetic, and the source explains why: in 2.0.x `TryRunBlock` does
`ExecuteMethod.Invoke(...)` and stores whatever comes back **without awaiting**. So an
`async Task Execute()` would "succeed" the instant the task was created, and a `Task` object would land in
`BlockOutput` keyed by `Task`. Playwright's API is async-only, so 2.1.0's `AddAsyncTestBlock` was a
precondition for writing a single Playwright block.

**Q19. Why is a "block" better than a page-object method?**
Granularity and self-containment. A page method still needs a caller to arrange data, assert, and clean
up. A block is a complete step — it declares its own inputs, does the work, asserts, and publishes its
output; the engine handles the rest. That's why 890 blocks compose into 722 tests instead of 722
bespoke procedures.

**Q20. How does the test method name reach the logs and trace files?**
The `TestBuilder` constructor's single parameter is `[CallerMemberName] string testMethodName = null`, so
the compiler injects the calling method's name. `PlaywrightFactory` then pulls `TestCase` out of the DI
container and uses `TestMethodName` for the trace title and filename.

**Q21. Is this actually UI testing?**
No — integration testing. A single pipeline drives the browser, calls the Gateway/MuleSoft/BUS APIs, and
queries Oracle CCB and MSSQL. `VerifyAutoPayIsNotActiveInCCB` and `VerifyOutageStatusInDB` assert the
back end really changed. Most features have both a `...UITests.cs` and a `...APITests.cs` class sharing
the same setup blocks.

**Q22. How do you handle something the wrapper doesn't support?**
`DriverHandler.WrappedDriver` gives you the raw `IWebDriver`. `TestBlocks/MyAvista/Login/UI/SignIn.cs`
uses it to reach Selenium 4's CDP `INetwork` API and stub `/account/contactLastUpdated` with a 200
response, and elsewhere to build a `SelectElement`. The wrapper adds retry without becoming a cage.

**Q23. How are tests scheduled and selected in CI?**
`azure-pipelines.yml`: `trigger: none` plus a nightly cron. Stage 1 builds and publishes to a file share;
stage 2 runs on a dedicated UI-automation pool with a 400-minute timeout, decrypts secrets into pipeline
variables, and runs `VSTest@2` with `testSelector: testPlan` — the AzDO **test plan/suite/configuration**
decides what runs, and `publishRunAttachments: true` collects screenshots and logs. Combined with
`TestEnvironment: "FromTestRun"`, QA can retarget a run without a code change.

**Q24. If you owned this framework, what would you change first?**
Three things: (1) finish the Playwright migration and delete the Selenium stack, which removes the
dual-browser cost in `AddMyAvistaHarness()` and the sync-over-async factory; (2) split the single xUnit
collection so independent tests parallelise — that 400-minute window is the real bottleneck; (3) fix
`GetAccountFromTurboQuery` — the off-by-one `r.Next(0, accts.Length - 1)` never selects the last account,
and the `// TEMPORARY CHANGE` random-selection workaround is masking a TurboQuery caching bug worth
root-causing.

**Q25. Sell me the framework versus plain Selenium + POM in 30 seconds.**
Plain POM reuses pages; this reuses steps — 890 blocks compose into 722 tests, so the marginal cost of a
new test is a few lines and one bug fix propagates to hundreds. Flake is designed out at the interaction
level rather than retried at the test level, so there are no sleeps in the live code. Mistakes fail at
build time instead of two minutes into a browser session. And failures arrive with block-level logs,
serialised inputs and outputs, screenshots and traces — because the engine mediates every step, evidence
is free.

---

## 23. Appendix — how the internals were verified

I state internals as fact where I could check them, so you can defend them under questioning.

**Every library-internals claim in this document is now read from source** in
`AvistaCode/Intellitect Test Framework/` and `AvistaCode/Intellitect Selenate/`. The earlier revision of
this document derived them by reflecting and IL-scanning the shipped assemblies; where the source
disagreed, the source won. **There are no `[reconstructed]` claims left.**

| Claim | Source of truth |
|---|---|
| Every `AddDependency*` is `AddSingleton`; blocks are `AddTransient`; **no `AddScoped` anywhere** | `TestBuilder.cs` — corrects the earlier "scoped service" wording |
| `ActivateObject` checks `BlockOutput` **before** the container, then falls back to an interface reverse-lookup | `TestCase.ActivateObject` — was previously marked `[reconstructed]`, now confirmed |
| `Build()` registers the `TestCase` itself: `Services.AddSingleton(testCase)` | `TestBuilder.Build()` — explains how blocks and `PlaywrightFactory` resolve `TestCase` |
| The `TestBuilder` ctor calls `AddLogger<DebugLogger>()` — a logger always exists | `TestBuilder` constructor |
| `TestBuilder([CallerMemberName] string? testMethodName = null)` | `TestBuilder.cs` (also confirmed earlier via attribute reflection) |
| `ThrowOnFinallyBlockException = true` by default; exact throw messages | `TestCase.cs` field initialiser + the three-branch throw block |
| Validation is order-sensitive; only **first-level** dependencies are checked | `GatherDependencies` appends to `outputs` *after* the input checks; `CheckContainerForFirstLevelDependency` |
| `Build()` throws one `AggregateException` with every problem | `TestBuilder.Build()` |
| A **null** return publishes nothing; `TargetInvocationException.InnerException` is unwrapped | `TestCase.TryRunBlock` |
| Every writable public property must resolve or the block fails | `TestCase.TrySetBlockProperties` |
| The `TryBuildBlock` fallback exists because DI can't see `BlockOutput` | `TestCase.TryGetBlock` catch clause + `TryBuildBlock` |
| Exact validation error strings | The library's own `Tests/ErrorMessages.cs` + `ExecuteOverrideTests.cs` |
| Selenate defaults 15s / 100ms; `Wait` is a fresh `DefaultWait` per access | `HandlerBase.cs` (also confirmed earlier by decoding `ldc.r8` constants) |
| Per-operation ignored-exception sets (14 of them) | Each method in `ElementHandler.cs` / `ElementsHandler.cs` / `DriverHandler.cs` |
| `WaitForEnabled` uses `when (ex.InnerException is null)` to mean "found but disabled" | `ElementHandler.WaitForEnabled` + its source comment |
| `GetElementHandlers()` synthesises `:nth-of-type(n)` / `[n]` locators, CSS/XPath only | `ElementsHandler.GetElementHandlers` |
| `WebDriverFactory` always maximises and sets `PageLoad = 2 min` | `WebDriverFactory.GetDriver` |
| **Version drift**: source vs the 3.1.0.6 binary (`Click`/`SendKeys` ignore lists, `GetElementHandlers` signature) | Source compared against IL of `bin/Debug/net48/IntelliTect.TestTools.Selenate.dll` (`ProductVersion 3.1.0.6+3e5e72e8…`) |
| Async block methods are new in 2.1.0 | Absent from both the checked-out source and the 2.0.0-beta-8 assembly; called from `PWR`'s `Tests/` and `TestBuilderExtensions.cs` |
| The library's own `ExampleTests` no longer compiles against its own source | Calls the removed `ExecuteTestCase()`, and passes two `string` overrides — which `CreateBlock` rejects as `AlreadyAddedError` |
| Usage counts (4,720 `AddTestBlock`, 722 `[Fact]`, 890 blocks, 1,334 `ElementHandler`, …) | ripgrep over `PWR/Avista.Web-2.IntegrationTests` |
| `Selenium/**/Pages` and `Components` are 100% commented out | Counted non-comment, non-blank lines: **0** in 28 + 11 files |

**Key files to reread before an interview**

Library internals — read these two documents rather than the DLLs:
[INTELLITECT-TESTFRAMEWORK-INTERNALS.md](INTELLITECT-TESTFRAMEWORK-INTERNALS.md) and
[INTELLITECT-SELENATE-INTERNALS.md](INTELLITECT-SELENATE-INTERNALS.md). The highest-value source files
behind them are `TestBuilder.cs` (327 lines), `TestCase.cs` (432 lines), `ElementHandler.cs` (387 lines),
and the framework's own `Tests/ErrorMessages.cs`.

Avista integration:

| File | Why |
|---|---|
| `PWR/.../Tests/BaseTest.cs` | Entry point; the four injected factories |
| `PWR/.../Utilities/TestBuilderExtensions.cs` | The DSL; `AddMyAvistaHarness` is the whole DI story |
| `PWR/.../Tests/AlwaysOnTests/AlwaysOnUITests.cs` | Canonical pipeline, sync + async in one class |
| `PWR/.../TestBlocks/TestBlock.cs`, `SeleniumTestBlock.cs`, `PlaywrightTestBlock.cs` | The three base classes |
| `PWR/.../TestBlocks/CCB/DB/GetAccountFromTurboQuery.cs` + `PopulateAccount.cs` | Output chaining in 20 lines |
| `PWR/.../TestBlocks/MyAvista/Login/UI/SignIn.cs` | Selenate usage + the `WrappedDriver` CDP escape hatch |
| `PWR/.../Harness/MyAvista/Frontend/UI/MyAvistaHarness.cs` vs `Harness.cs` | Facade + migration checklist |
| `PWR/.../Harness/MyAvista/Frontend/UI/SignIn/SignInPage.cs` | Selenate page object |
| `PWR/.../Harness/MyAvista/Frontend/UI/AlwaysOn/AlwaysOnPage.cs` | Playwright page object + row wrapper |
| `PWR/.../Tests/AppInfoSettingsFactory.cs` | Config resolution incl. `FromTestRun` |
| `PWR/.../Tests/PlaywrightFactory.cs` | Lifecycle, tracing, disposal order |
| `PWR/.../Utilities/LogToXUnit.cs`, `MultiTargetLogger.cs` | The two `ITestCaseLogger` adapters |
| `Selenium/.../Pages/BasePage.cs` (commented) | The "before" picture for the comparison |
