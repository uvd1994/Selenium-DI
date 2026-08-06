# IntelliTect.TestTools.TestFramework — Complete Internals
### Line-by-line source walkthrough, for explaining the framework in depth in interviews

> **Source**: `AvistaCode/Intellitect Test Framework/TestTools.TestFramework/`
> (GitHub: `IntelliTect/TestTools.TestFramework`, MIT, `netstandard2.0`, `LangVersion 11`,
> `Nullable enable`, `TreatWarningsAsErrors`, deps: `Microsoft.Extensions.DependencyInjection 7.0.0`,
> `System.Text.Json 7.0.1`)
>
> **Everything here is read from source**, not inferred. Companion documents:
> [INTELLITECT-SELENATE-INTERNALS.md](INTELLITECT-SELENATE-INTERNALS.md) (the browser layer) and
> [SELENATE-TESTFRAMEWORK-GUIDE.md](SELENATE-TESTFRAMEWORK-GUIDE.md) (how Avista uses both).
>
> **Version note:** this checked-out source is the **pre-async 2.0.x line**. It has no
> `AddAsyncTestBlock`/`AddAsyncFinallyBlock` and no `ExecuteTestCase()`. Avista's `PWR` project
> references **2.1.0**, which added the async block methods. See [§14](#14-version-drift).

---

## Contents

1. [The whole library is 911 lines](#1-the-whole-library-is-911-lines)
2. [The public contract — 8 types](#2-the-public-contract--8-types)
3. [`Block` — the metadata record](#3-block--the-metadata-record)
4. [`TestBuilder` — registration phase](#4-testbuilder--registration-phase)
5. [`Build()` — the validation phase, line by line](#5-build--the-validation-phase-line-by-line)
6. [`TestCase.Execute()` — the execution phase, line by line](#6-testcaseexecute--the-execution-phase-line-by-line)
7. [The resolution algorithm — `ActivateObject`](#7-the-resolution-algorithm--activateobject)
8. [The three injection channels](#8-the-three-injection-channels)
9. [Exception routing and the throw matrix](#9-exception-routing-and-the-throw-matrix)
10. [Lifetimes and isolation — the truth about DI here](#10-lifetimes-and-isolation)
11. [Logging — `ITestCaseLogger` and `DebugLogger`](#11-logging)
12. [Complete error-message catalogue](#12-complete-error-message-catalogue)
13. [First-level vs second-level dependencies](#13-first-level-vs-second-level-dependencies)
14. [Version drift](#14-version-drift)
15. [Design critique — bugs, smells, and the author's own TODOs](#15-design-critique)
16. [Patterns and principles in the implementation](#16-patterns-and-principles-in-the-implementation)
17. [Whiteboard diagrams](#17-whiteboard-diagrams)
18. [Interview Q&A — deep internals](#18-interview-qa--deep-internals)
19. [The 3-minute whiteboard script](#19-the-3-minute-whiteboard-script)

---

## 1. The whole library is 911 lines

```
IntelliTect.TestTools.TestFramework/
├── TestBuilder.cs        327 lines   registration + validation
├── TestCase.cs           432 lines   the execution engine
├── DebugLogger.cs         68 lines   default logger
├── TestCaseException.cs   36 lines   custom exception
├── Block.cs               23 lines   internal metadata holder
├── ITestCaseLogger.cs     13 lines   logging contract
├── ITestBlock.cs           6 lines   block marker
└── TestBlock.cs            6 lines   convenience base
                          ─────
                           911 lines
```

> **Interview framing:** "It's 911 lines. Two classes do the real work: `TestBuilder` (registration and
> validation) and `TestCase` (execution). Everything else is a contract or a data holder. The power comes
> from combining reflection with `Microsoft.Extensions.DependencyInjection` — not from volume."

**The two-phase design is the single most important structural fact:**

```
PHASE 1 — BUILD (no side effects on the system under test)
    TestBuilder: accumulate registrations + block order
    Build():     reflect every block, prove every dependency is satisfiable
                 → throw AggregateException of ALL problems at once
PHASE 2 — EXECUTE (touches browsers, APIs, databases)
    TestCase.Execute(): build the container, run blocks in order,
                        pipe outputs, always run finally blocks, then throw
```

Nothing expensive happens in phase 1. That's why a mis-wired test costs milliseconds, not a browser session.

---

## 2. The public contract — 8 types

```csharp
// ITestBlock.cs — the marker. Note: getter only.
public interface ITestBlock
{
    ITestCaseLogger? Log { get; }
}

// TestBlock.cs — the convenience base. Note: adds a SETTER, which is what makes injection work.
public class TestBlock : ITestBlock
{
    public ITestCaseLogger? Log { get; set; }
}

// ITestCaseLogger.cs — the entire logging contract
public interface ITestCaseLogger
{
    TestCase TestCase { get; }
    string? CurrentTestBlock { get; set; }
    void Debug(string message);
    void Info(string message);
    void Critical(string message);
    void TestBlockInput(object input);
    void TestBlockOutput(object output);
}
```

> **A detail worth knowing:** `ITestBlock.Log` is get-only, but `TestBlock.Log` adds `set`.
> Property injection only fills **writable** properties (`prop.CanWrite`). So a block implementing
> `ITestBlock` directly with a get-only `Log` silently gets no logger — the framework's own test data
> does exactly this in `SomeTestBlock`:
> ```csharp
> public class SomeTestBlock : ITestBlock
> {
>     public ITestCaseLogger? Log { get; }        // no setter → never injected
>     public bool Execute(SomeDependency dep) { ... }
> }
> ```
> This is why Avista's own `TestBlocks/TestBlock.cs` declares `public ITestCaseLogger Log { get; set; }`.

Also public: `TestBuilder`, `TestCase`, `DebugLogger`, `TestCaseException`.
Internal: `Block`.

---

## 3. `Block` — the metadata record

```csharp
internal class Block
{
    public Block(Type type, MethodInfo execute) { Type = type; ExecuteMethod = execute; }

    internal Type Type { get; set; }
    internal bool IsFinallyBlock { get; set; }
    internal ParameterInfo[] ConstructorParams { get; set; } = Array.Empty<ParameterInfo>();
    internal MethodInfo ExecuteMethod { get; set; }
    internal ParameterInfo[] ExecuteParams { get; set; } = Array.Empty<ParameterInfo>();
    internal Dictionary<Type, object> ExecuteArgumentOverrides { get; set; } = new();
    internal PropertyInfo[] PropertyParams { get; set; } = Array.Empty<PropertyInfo>();
}
```

23 lines. This is **the reflection cache**: `Build()` fills it once, `Execute()` reads it. Reflection
happens at build time, not per-invocation — which is why the engine's overhead is negligible next to a
browser action.

Note `ExecuteArgumentOverrides` is `Dictionary<Type, object>`. **That one field is the origin of the
framework's sharpest constraint** — you cannot pass two `string`s to one block. See [§12](#12-complete-error-message-catalogue).

---

## 4. `TestBuilder` — registration phase

### 4.1 The constructor

```csharp
public TestBuilder([CallerMemberName] string? testMethodName = null)
{
    TestMethodName = testMethodName ?? "UndefinedTestMethodName";
    AddLogger<DebugLogger>();
}
```

Two things happen for free:

1. **`[CallerMemberName]`** — the C# *compiler* substitutes the calling method's name at the call site.
   `new TestBuilder()` inside `public void AlwaysOnVerifyUi()` produces `TestMethodName ==
   "AlwaysOnVerifyUi"`. Zero runtime cost, zero boilerplate. Fallback string is
   `"UndefinedTestMethodName"` (e.g. if constructed from a field initializer or reflectively).
2. **A default logger is always registered** — `DebugLogger`. You are never in a "no logger" state
   unless you explicitly call `RemoveLogger()`.

### 4.2 All state is private

```csharp
private string? TestCaseName { get; set; }
private string TestMethodName { get; set; }
private int TestCaseId { get; set; }
private List<Block> TestBlocks { get; } = new();
private List<Block> FinallyBlocks { get; } = new();
private IServiceCollection Services { get; } = new ServiceCollection();
private bool HasLogger { get; set; } = true;
private List<Exception> ValidationExceptions { get; } = new();
```

**Each `TestBuilder` owns a brand-new `ServiceCollection`.** There is no global container, no static
state, no cross-test bleed. This single line is the framework's entire isolation story.

### 4.3 Registration methods — exactly what each one does

| Method | One-line body |
|---|---|
| `AddTestCaseId(int)` | `TestCaseId = testCaseKey` |
| `AddTestCaseName(string)` | `TestCaseName = testCaseName` |
| `AddTestBlock<T>(params object[])` `where T : ITestBlock` | `TestBlocks.Add(CreateBlock<T>(false, args))` |
| `AddFinallyBlock<T>(params object[])` `where T : ITestBlock` | `FinallyBlocks.Add(CreateBlock<T>(true, args))` |
| `AddDependencyService<T>(Func<IServiceProvider, object>)` | `Services.AddSingleton(typeof(T), serviceFactory)` |
| `AddDependencyService<T>()` | `Services.AddSingleton(typeof(T))` |
| `AddDependencyService<TService, TImpl>()` | `Services.AddSingleton(typeof(TService), typeof(TImpl))` |
| `AddDependencyInstance(object)` | null-check → `Services.AddSingleton(objToAdd.GetType(), objToAdd)` |
| `AddDependencyInstance<T>(object)` | null-check → `Services.AddSingleton(typeof(T), objToAdd)` |
| `AddLogger<T>()` `where T : ITestCaseLogger` | `RemoveLogger()` → `AddSingleton(typeof(ITestCaseLogger), typeof(T))` → `HasLogger = true` |
| `RemoveLogger()` | find + remove the `ITestCaseLogger` `ServiceDescriptor` → `HasLogger = false` |

**Every registration is `AddSingleton`. There is no `AddScoped` or `AddTransient` for dependencies.**
Only test blocks are transient (§4.4). This matters — see [§10](#10-lifetimes-and-isolation).

Note `AddDependencyInstance(object)` keys on `objToAdd.GetType()` — the **runtime** type. Hand it an
`Account` typed as `object` and it still registers under `Account`. Hand it something whose runtime type
is a derived class and it registers under the derived class, not the base — which is why the typed
overload `AddDependencyInstance<T>(object)` exists.

### 4.4 `CreateBlock<T>` — where a block becomes metadata

```csharp
private Block CreateBlock<T>(bool isFinally, params object[] args)
{
    Services.AddTransient(typeof(T));                      // ← blocks are TRANSIENT

    MethodInfo execute = FindExecuteMethod(typeof(T));
    Block b = new(typeof(T), execute);
    foreach (object a in args)
    {
        if (b.ExecuteArgumentOverrides.ContainsKey(a.GetType()))
        {
            ValidationExceptions.Add(new ArgumentException(
                $"TestBlock: {typeof(T)} - Multiple execute argument overrides of the same type are not allowed: {a.GetType()}"));
        }
        else
        {
            b.ExecuteArgumentOverrides.Add(a.GetType(), a);
        }
    }
    b.IsFinallyBlock = isFinally;
    return b;
}
```

Three facts:

- **Blocks are registered `AddTransient`**, so the same block type added twice gets two fresh instances.
  A block cannot accidentally carry state between its own invocations.
- Argument overrides are keyed by `a.GetType()` — the runtime type of the value you passed.
  Passing `("a", "b")` → duplicate `System.String` key → validation error, accumulated not thrown.
- `IsFinallyBlock` is the *only* difference between a test block and a finally block. Same class, same
  activation path, same injection. Only the registration list and the exception routing differ.

### 4.5 `FindExecuteMethod` — convention over configuration

```csharp
private static MethodInfo FindExecuteMethod(Type type)
{
    List<MethodInfo>? executeMethod =
        type.GetMethods().Where(m => m.Name.ToUpperInvariant() == "EXECUTE").ToList();
    if (executeMethod.Count is not 1)
    {
        // Don't add to validation messages we don't have any reasonable assurance what the dependencies should be.
        throw new InvalidOperationException(
            $"TestBlock: {type} - There must be one and only one Execute method on a test block.");
    }
    return executeMethod[0];
}
```

- Match is **case-insensitive** (`ToUpperInvariant() == "EXECUTE"`) — `execute`, `Execute`, `EXECUTE` all work.
- `type.GetMethods()` returns public instance + static + **inherited** methods. So an `Execute` on a base
  class counts, and a base-class `Execute` plus a derived `Execute` = 2 matches = throw.
- **Zero or two-plus `Execute` methods throws immediately**, it is *not* accumulated into
  `ValidationExceptions`. The code comment explains why: without knowing which `Execute` is intended,
  the framework can't reason about dependencies at all, so continuing would produce nonsense errors.
- **No overloads allowed.** This is the price of convention over configuration.

### 4.6 `GatherDependencies` — building the input set

```csharp
private void GatherDependencies(Block tb, List<Type?> outputs)
{
    ConstructorInfo[]? constructors = tb.Type.GetConstructors();

    if (constructors.Length > 1)
    {
        throw new InvalidOperationException(
            $"TestBlock: {tb.Type} - TestFramework supports zero or one constructors on test blocks.");
    }

    tb.ConstructorParams = constructors[0].GetParameters();
    tb.PropertyParams    = tb.Type.GetProperties();
    tb.ExecuteParams     = tb.ExecuteMethod.GetParameters();
    // Currently do not support Fields. Should we check for them anyway at least to throw?

    HashSet<Type> inputs = new();
    foreach (var c in tb.ConstructorParams) inputs.Add(c.ParameterType);
    foreach (var p in tb.PropertyParams) if (p.CanWrite) inputs.Add(p.PropertyType);
    foreach (var e in tb.ExecuteParams) inputs.Add(e.ParameterType);

    if (!HasLogger) inputs.RemoveWhere(i => i == typeof(ITestCaseLogger));

    // ... override validation (see below) ...

    foreach (Type i in inputs)
        CheckContainerForFirstLevelDependency(i, outputs,
            $"TestBlock: {tb.Type} - Unable to satisfy test block input: {i}.");

    Type executeReturns = tb.ExecuteMethod.ReturnType;
    if (executeReturns != typeof(void)) outputs.Add(executeReturns);   // ← AFTER the checks
}
```

Six things to note, all of which are interview-worthy:

1. **Zero or one constructor.** More than one → immediate throw. (A subtlety: `GetConstructors()`
   returns only *public* constructors, and the code then indexes `constructors[0]` unguarded — a class
   whose only constructor is private would throw `IndexOutOfRangeException`.)
2. **Inputs are a `HashSet<Type>`** — the union of constructor params, writable property types, and
   `Execute` params. Duplicates across channels collapse to one requirement.
3. **`p.CanWrite` gate.** Read-only properties are ignored entirely, both here and at execution time.
4. **Fields are not supported** — and the author's own comment flags that they aren't even detected to
   throw. A `public MyDep Dep;` field on a block is silently never injected.
5. **`outputs.Add(...)` happens after the input checks for this block.** Consequences:
   - a block cannot satisfy its own input from its own output;
   - `outputs` accumulates across blocks in registration order, so **validation is order-sensitive** —
     exactly matching runtime behaviour.
6. **`outputs` is shared across test blocks *and* finally blocks**, in that order, so a finally block
   may consume anything any earlier block returns. That's what makes `DeleteMembership(creds, …)` valid.

Order-sensitivity is asserted by the framework's own test:

```csharp
[Fact]
public void BuildWithExecuteOverrideOutOfOrderReturnThrowsAggregateException()
{
    TestBuilder builder = new();
    builder
        .AddTestBlock<ExampleTestBlockWithExecuteArg>(true)     // needs string; got bool override
        .AddTestBlock<ExampleTestBlockWithStringReturn>();      // supplies string — TOO LATE
    var result = Assert.Throws<AggregateException>(() => builder.Build());
    ValidateAggregateException(result, 2,
        ErrorMessages.MismatchedExecuteOverrideError,
        ErrorMessages.MissingInputError);
}
```

### 4.7 Override validation

```csharp
if (tb.ExecuteArgumentOverrides.Count is not 0)
{
    if (tb.ExecuteArgumentOverrides.Count > tb.ExecuteParams.Length)
    {
        ValidationExceptions.Add(new ArgumentException(
            $"TestBlock: {tb.Type} - Too many execute overrides were provided. " +
            "More were handed in than parameters on Execute method."));
    }
    else
    {
        foreach (KeyValuePair<Type, object> eao in tb.ExecuteArgumentOverrides)
        {
            if (!tb.ExecuteParams.Any(ep => ep.ParameterType == eao.Key))
            {
                ValidationExceptions.Add(new ArgumentException(
                    $"TestBlock: {tb.Type} - Unable to find corresponding Execute parameter for override argument {eao}"));
            }
            else
            {
                inputs.Remove(eao.Key);      // satisfied — don't ask the container for it
            }
        }
    }
}
```

Three distinct override errors: too many, type mismatch, and (from `CreateBlock`) duplicate type.
Matching an override **removes** the type from `inputs`, which is why
`.AddTestBlock<VerifyRngEnrollPageUI>("ScenarioName")` needs no `string` in the container.

Note the `else` branch: if you provide too many overrides, **no** override is matched, so you also get
`MissingInputError` for the real parameter. That's why the framework's tests assert **2** inner
exceptions for that case.

### 4.8 `CheckContainerForFirstLevelDependency`

```csharp
private void CheckContainerForFirstLevelDependency(Type type, List<Type?> outputs, string errorMessage)
{
    ServiceDescriptor? obj = Services.FirstOrDefault(
        x => x.ServiceType == type || x.ImplementationType == type);
    if (obj is null)
    {
        Type? output = outputs.FirstOrDefault(o => o == type || o == type);   // note: duplicated clause
        if (output is null)
        {
            if (type is ITestCaseLogger) return;                             // note: always false
            ValidationExceptions.Add(new InvalidOperationException(errorMessage));
        }
    }
}
```

**Resolution check order at build time: container → previous block outputs → error.**

Note it matches `ServiceType == type` **or** `ImplementationType == type`. That's what makes this work —
a block can ask for the concrete type even though only the interface was registered:

```csharp
// Framework's own test: ResolverTests
new TestBuilder()
    .AddDependencyService<IExampleDataInterface, ExampleImplementation>()
    .AddTestBlock<ImplementationBlock>()      // Execute(ExampleImplementation) — resolves!
    .Build();
```

Two genuine code defects visible in these seven lines (good "have you read the source?" material):

- `o == type || o == type` — the same clause twice. Harmless, but clearly a typo.
- `if (type is ITestCaseLogger) return;` — `type` is a `System.Type`, and `System.Type` does not
  implement `ITestCaseLogger`, so this is **always false**. Dead code. The real logger handling is the
  `if (!HasLogger) inputs.RemoveWhere(...)` line in `GatherDependencies`.

---

## 5. `Build()` — the validation phase, line by line

```csharp
public TestCase Build()
{
    if (string.IsNullOrWhiteSpace(TestCaseName))
    {
        TestCaseName = TestMethodName;                     // 1. friendly name defaults to method name
    }

    TestCase testCase = new(TestCaseName!, TestMethodName, TestCaseId, Services);
    testCase.HasLogger = HasLogger;
    Services.AddSingleton(testCase);                       // 2. the TestCase is itself injectable

    // Probably need to profile all of this for performance at some point.
    // Need to make sure if we're running hundreds or thousands of tests that we're not adding significant amount of time to that.

    List<Type?> outputs = new();
    foreach (Block tb in TestBlocks)                       // 3. validate test blocks in order
    {
        GatherDependencies(tb, outputs);
        testCase.TestBlocks.Add(tb);
    }

    foreach (Block fb in FinallyBlocks)                    // 4. then finally blocks, same outputs list
    {
        GatherDependencies(fb, outputs);
        testCase.FinallyBlocks.Add(fb);
    }

    if (ValidationExceptions.Count > 0)                    // 5. ALL problems, one exception
    {
        throw new AggregateException(ValidationExceptions);
    }

    return testCase;
}
```

**Step 2 is the one people miss:** `Services.AddSingleton(testCase)` registers the `TestCase` itself in
its own container. That's how any block can declare `Execute(TestCase tc, …)` and read
`tc.TestCaseName` / `tc.TestMethodName` / `tc.TestCaseId` — and how Avista's `PlaywrightFactory` names
its trace file:

```csharp
if (service.GetService(typeof(TestCase)) is not TestCase testCase)
    throw new NotFoundException("Unable to fetch the TestCase from DI container");
await _context.Tracing.StartAsync(new TracingStartOptions { Title = $"{testCase.TestMethodName}", … });
```

It's also how `DebugLogger` gets its `TestCase` — via constructor injection, since
`DebugLogger(TestCase testCase)` is resolved from the same container.

**Step 5** is why you should always read *all* inner exceptions of a `Build()` failure. You get every
unsatisfied dependency in one shot rather than fixing them one run at a time.

> **`Build()` has no side effects on the system under test.** No container is built, no factory delegate
> is invoked, no browser opens. It is pure reflection over your types plus set membership checks against
> `Services`.

---

## 6. `TestCase.Execute()` — the execution phase, line by line

### 6.1 State

```csharp
public string TestCaseName { get; }              // friendly name (defaults to method name)
public string TestMethodName { get; }            // from [CallerMemberName]
public int TestCaseId { get; }                   // 0 if unset
public bool ThrowOnFinallyBlockException { get; set; } = true;     // ← default TRUE
public bool Passed { get; set; }

internal List<Block> TestBlocks { get; set; } = new();
internal List<Block> FinallyBlocks { get; set; } = new();
internal bool HasLogger { get; set; } = true;

private ITestCaseLogger? Log { get; set; }
private IServiceCollection ServiceCollection { get; }
private Dictionary<Type, object> BlockOutput { get; } = new();     // ← the dataflow bus
private Exception? TestBlockException { get; set; }                // ← at most ONE
private List<Exception> FinallyBlockExceptions { get; } = new();   // ← many
```

`TestBlockException` is a single value, not a list, because the test-block loop stops at the first
failure. `FinallyBlockExceptions` is a list because every finally block runs regardless.

### 6.2 The method

```csharp
public void Execute()
{
    ServiceProvider services = ServiceCollection.BuildServiceProvider();   // (A)
    using (var testCaseScope = services.CreateScope())                     // (B) ONE scope
    {
        Log = testCaseScope.ServiceProvider.GetService<ITestCaseLogger>(); // (C)
        if (Log is not null) Log.CurrentTestBlock = "N/A";
        Log?.Info($"Starting test case: {TestCaseName}");

        foreach (var tb in TestBlocks)                                     // (D) test blocks
        {
            if (Log is not null) Log.CurrentTestBlock = tb.Type.ToString();
            Log?.Debug($"Starting test block: {tb.Type}");

            if (!TryGetBlock(testCaseScope, tb, out object testBlockInstance)) break;
            if (!TrySetBlockProperties(testCaseScope, tb, testBlockInstance)) break;
            if (!TryGetExecuteArguments(testCaseScope, tb, out List<object?> executeArgs)) break;

            if (!TryRunBlock(tb, testBlockInstance, executeArgs))
            {
                if (TestBlockException is null)
                {
                    TestBlockException = new(
                        $"Unknown error occurred while running test block {tb}. " +
                        "Please file an issue: https://github.com/IntelliTect/TestTools.TestFramework/issues");
                }
                break;                                                     // FAIL FAST
            }
        }

        foreach (var fb in FinallyBlocks)                                  // (E) finally blocks
        {
            if (Log is not null) Log.CurrentTestBlock = fb.Type.ToString();
            Log?.Debug($"Starting finally block: {fb.Type}");

            if (!TryGetBlock(testCaseScope, fb, out var finallyBlockInstance)) continue;   // CONTINUE
            if (!TrySetBlockProperties(testCaseScope, fb, finallyBlockInstance)) continue;
            if (!TryGetExecuteArguments(testCaseScope, fb, out List<object?> executeArgs)) continue;

            if (!TryRunBlock(fb, finallyBlockInstance, executeArgs))
            {
                Log?.Critical($"Finally block failed: {FinallyBlockExceptions.LastOrDefault()}");
            }
        }

        if (TestBlockException is null)                                    // (F)
        {
            Passed = true;
            Log?.Info("Test case finished successfully.");
        }
        else
        {
            Log?.Critical($"Test case failed: {TestBlockException}");
        }
    }                                                                      // (G) scope disposed

    services.Dispose();                                                    // (H) provider disposed

    // This seems... gross. Revisit after sleeping.
    // Maybe call out in a code review.
    // ... (I) throw matrix — see §9
}
```

**The eight things to say about this method:**

| | Point |
|---|---|
| **(A)** | The container is built **per execution**, from the collection the builder assembled. Re-executing the same `TestCase` builds a fresh provider — but `BlockOutput` and the exception fields are **not** reset, so a `TestCase` is effectively single-use. |
| **(B)** | **One scope for the entire test case** — test blocks *and* finally blocks. So teardown can still use the browser and HTTP clients. |
| **(C)** | The logger is resolved before anything else, so even activation failures are logged. `GetService` (not `GetRequiredService`) — a removed logger yields `null` and every call site uses `Log?.`, so the engine works logger-free. |
| **(D)** | Test blocks: `break` on any failure. **Fail fast** — no point running step 5 if step 4 didn't produce its output. |
| **(E)** | Finally blocks: `continue` on any failure. **Every** finally block gets a chance, even if an earlier one couldn't be activated. |
| **(F)** | `Passed = true` only when `TestBlockException is null`. Note from the XML docs: a failing finally block leaves `Passed == true` internally, "but most unit test frameworks will mark the test failed" — because `Execute()` still throws. |
| **(G)/(H)** | Disposal is **after** the finally blocks. `IWebDriver`, `IPage`, `HttpClient`, `PlaywrightFactory` — anything `IDisposable` registered as a singleton — is disposed here by the provider. This is the framework's resource cleanup, and it's automatic. |
| **(I)** | Throwing happens **after** disposal, so an exception can never leak a browser process. |

The `TryRunBlock` fallback message ("Unknown error occurred… Please file an issue") is a defensive
guard: it means `TryRunBlock` returned `false` without recording *why*. If you ever see it, the
framework itself has a hole.

### 6.3 `TryGetBlock` — activation with a manual fallback

```csharp
private bool TryGetBlock(IServiceScope scope, Block block, out object blockInstance)
{
    HandleFinallyBlock(block,
        () => Log?.Debug($"Attempting to activate test block: {block.Type}"),
        () => Log?.Debug($"Attempting to activate finally block: {block.Type}"));

    bool result = false;
    object? foundBlock = null;
    try
    {
        foundBlock = scope.ServiceProvider.GetService(block.Type);
        if (foundBlock is null)
        {
            HandleFinallyBlock(block,
                () => TestBlockException = new InvalidOperationException($"Unable to find test block: {block.Type}"),
                () => FinallyBlockExceptions.Add(new InvalidOperationException($"Unable to find finally block: {block.Type}")));
        }
    }
    catch (InvalidOperationException e)
    {
        // Only try to re-build the test block if we get an InvalidOperationException.
        // That implies the block was found but could not be activated.
        Log?.Debug($"Unable to activate from DI service, attempting to re-build block: {block.Type}. Original error: {e}");
        _ = TryBuildBlock(scope, block, out foundBlock);
    }

    if (foundBlock is not null) { blockInstance = foundBlock; result = true; }
    else { blockInstance = new object(); }
    return result;
}
```

**Why the fallback exists — this is the best "did you actually read it?" answer in the whole library.**

The DI container knows nothing about `BlockOutput`. So if a block takes a *constructor* parameter whose
value came from an earlier block's return value, `GetService(block.Type)` throws
`InvalidOperationException` ("unable to resolve service"). The framework catches exactly that, and falls
back to `TryBuildBlock`, which resolves constructor arguments through `ActivateObject` — the resolver
that *does* check `BlockOutput` first:

```csharp
private bool TryBuildBlock(IServiceScope scope, Block block, out object? blockInstance)
{
    List<object?> blockParams = new();
    foreach (ParameterInfo? c in block.ConstructorParams)
    {
        object? obj = ActivateObject(scope, block, c.ParameterType, "constructor argument");
        if (obj is null && !CheckForITestLogger(c.ParameterType)) { blockInstance = null; return false; }
        blockParams.Add(obj);
    }
    blockInstance = Activator.CreateInstance(block.Type,
        BindingFlags.CreateInstance | BindingFlags.Public | BindingFlags.Instance | BindingFlags.OptionalParamBinding,
        null, blockParams.ToArray(), CultureInfo.CurrentCulture);
    return true;
}
```

`BindingFlags.OptionalParamBinding` means constructors with defaulted parameters work.
Note the caller ignores the return value (`_ = TryBuildBlock(...)`) and instead checks
`foundBlock is not null` — so the `false` return path is effectively only communicated through the
`out` parameter being null.

### 6.4 `TrySetBlockProperties` — property injection

```csharp
private bool TrySetBlockProperties(IServiceScope scope, Block block, object blockInstance)
{
    foreach (PropertyInfo? prop in block.PropertyParams)
    {
        if (!prop.CanWrite)
        {
            Log?.Debug($"Skipping property {prop}. No setter found.");
            continue;
        }

        object? obj = ActivateObject(scope, block, prop.PropertyType, "property");
        if (obj is null)
        {
            if (CheckForITestLogger(prop.PropertyType)) continue;
            return false;                       // ← the whole BLOCK fails
        }

        prop.SetValue(blockInstance, obj);
        Log?.TestBlockInput(obj);               // ← properties are logged as inputs too
    }
    return true;
}
```

**Gotcha worth stating out loud in an interview:** *every* writable public property on a block must be
resolvable, or the block fails. Add a convenience `public string Foo { get; set; }` to a block and
forget to register a `string`, and the block dies with "Unable to find property: System.String" —
even if `Execute` never touches `Foo`. This is exactly why Avista's block base classes are minimal
(`MyAvista`, `Driver`, `Log`, `Page`) and why extra state lives in injected model objects instead of
ad-hoc properties.

It also explains the design of Avista's `TestBlock.MultiTargetLog`:

```csharp
public MultiTargetLogger MultiTargetLog => Log as MultiTargetLogger;   // get-only → skipped
```

Get-only, therefore never a dependency. If it had a setter, every test would need a
`MultiTargetLogger` registered.

### 6.5 `TryGetExecuteArguments` — the argument list

```csharp
private bool TryGetExecuteArguments(IServiceScope scope, Block block, out List<object?> executeArgs)
{
    executeArgs = new List<object?>();
    foreach (ParameterInfo? ep in block.ExecuteParams)
    {
        object? obj = null;
        if (block.ExecuteArgumentOverrides.Count > 0)
            block.ExecuteArgumentOverrides.TryGetValue(ep.ParameterType, out obj);   // 1. override

        if (obj is null)
        {
            obj = ActivateObject(scope, block, ep.ParameterType, "execute method argument"); // 2. output → 3. DI
            if (obj is null)
            {
                if (CheckForITestLogger(ep.ParameterType)) { executeArgs.Add(null); continue; }
                return false;
            }
        }

        executeArgs.Add(obj);
        Log?.TestBlockInput(obj);
    }
    return true;
}
```

Arguments are added **in `ExecuteParams` order**, so positional correctness is guaranteed by
construction. Every resolved argument is logged via `TestBlockInput` — that's the free diagnostic trail.

### 6.6 `TryRunBlock` — invoke and publish

```csharp
private bool TryRunBlock(Block block, object blockInstance, List<object?> executeArgs)
{
    bool result = false;
    HandleFinallyBlock(block,
        () => Log?.Debug($"Executing test block: {block.Type}"),
        () => Log?.Debug($"Executing finally block: {block.Type}"));

    try
    {
        object? output = block.ExecuteMethod.Invoke(blockInstance, executeArgs.ToArray());
        if (output is not null)                                  // ← null publishes NOTHING
        {
            Log?.TestBlockOutput(output);
            BlockOutput.Remove(output.GetType());                // last-writer-wins
            BlockOutput.Add(output.GetType(), output);
        }
        result = true;
    }
    catch (TargetInvocationException ex)
    {
        HandleFinallyBlock(block,
            () => TestBlockException = ex.InnerException,         // ← UNWRAPPED
            () => FinallyBlockExceptions.Add(ex.InnerException));
    }
    catch (ArgumentException ex) { /* route */ }
    catch (TargetParameterCountException ex)
    {
        ex.Data.Add("AdditionalInfo",
            "Test block failed: Mismatched count between Execute method arguments and supplied dependencies.");
        /* route */
    }

    if (result) Log?.Debug($"Test block completed successfully.");
    return result;
}
```

Four crucial behaviours:

1. **`BlockOutput` is keyed by `output.GetType()` — the runtime type**, not the declared return type.
   A method declared `object Execute()` returning an `Account` publishes under `Account`.
2. **`Remove` then `Add` = last-writer-wins.** Two blocks returning `Account` → the second replaces the
   first for all subsequent blocks. Deliberate: it's how `PopulateAccount` upgrades the bare `Account`
   from `GetAccountFromTurboQuery` into a hydrated one.
3. **A `null` return publishes nothing** — `if (output is not null)`. So `Account? Execute()` that
   returns null looks identical to a `void` block downstream, and the next block fails with
   "Unable to find execute method argument: Account". Non-obvious failure mode.
4. **`TargetInvocationException.InnerException` is unwrapped.** Reflection wraps everything the block
   throws; unwrapping means your `Assert.True(...)` failure surfaces as the actual xUnit assertion
   exception in the test output, not as a reflection wrapper. Without this line the framework would be
   unusable for diagnosis.

> **Consequence for async (in 2.0.x):** `Execute` returning `Task` is not awaited — the `Task` object
> itself gets stored in `BlockOutput` under `System.Threading.Tasks.Task`. This is precisely the hole
> that 2.1.0's `AddAsyncTestBlock` closes. See [§14](#14-version-drift).

### 6.7 `HandleFinallyBlock` — the routing switch

```csharp
private static void HandleFinallyBlock(Block block, Action testBlockAction, Action finallyBlockAction)
{
    if (block.IsFinallyBlock) finallyBlockAction();
    else testBlockAction();
}
```

Nine lines that keep the entire engine from being duplicated for finally blocks. Every place the engine
needs to either "record the single test failure" or "append to the finally failure list", or log
"test block" vs "finally block", it routes through here. **One code path, two behaviours.**

### 6.8 `CheckForITestLogger` — the no-logger escape valve

```csharp
private bool CheckForITestLogger(Type type)
{
    bool isLogger = false;
    if (!HasLogger && type == typeof(ITestCaseLogger))
    {
        TestBlockException = null;                                        // erase the error
        if (FinallyBlockExceptions.Count > 0)
            FinallyBlockExceptions.Remove(FinallyBlockExceptions.Last());
        isLogger = true;
    }
    return isLogger;
}
```

Only fires when you called `RemoveLogger()`. It **retroactively erases** the "unable to find
`ITestCaseLogger`" error that `ActivateObject` just recorded, so blocks declaring a logger dependency
still run with `null`. Note `Execute` args get `null` appended, and property injection just skips.

The author's own comment sits above it: *"Type checking every single time we find no dependency seems a
bit inefficient. Call this out specifically in a code review."*

---

## 7. The resolution algorithm — `ActivateObject`

This is the heart of the framework. Every dependency, in every channel, goes through it.

```csharp
private object? ActivateObject(IServiceScope scope, Block block, Type objectType, string targetMember)
{
    if (!BlockOutput.TryGetValue(objectType, out object? obj))          // ── 1. PREVIOUS BLOCK OUTPUT
    {
        try
        {
            obj = scope.ServiceProvider.GetService(objectType);         // ── 2. THE CONTAINER

            if (obj is null)                                           // ── 3. INTERFACE REVERSE-LOOKUP
            {
                foreach (var i in objectType.GetInterfaces())
                {
                    IEnumerable<object?> objs = scope.ServiceProvider.GetServices(i);
                    obj = objs.FirstOrDefault(o => o?.GetType() == objectType);
                    if (obj is not null) break;
                }
            }
        }
        catch (InvalidOperationException e)
        {
            // dependency IS present but FAILED TO ACTIVATE
            HandleFinallyBlock(block,
                () => TestBlockException = new InvalidOperationException(
                    $"Test Block - {block.Type} - Error attempting to activate {targetMember}: {objectType}: {e}"),
                () => FinallyBlockExceptions.Add(new InvalidOperationException(
                    $"Finally Block = {block.Type} - Error attempting to activate {targetMember}: {objectType}: {e}")));
        }
    }

    // If we've already set an exception, i.e. the GetService call above failed, don't override it.
    if (obj is null && TestBlockException is null)
    {
        HandleFinallyBlock(block,                                      // dependency is NOT PRESENT
            () => TestBlockException = new InvalidOperationException(
                $"Test Block - {block.Type} - Unable to find {targetMember}: {objectType}"),
            () => FinallyBlockExceptions.Add(new InvalidOperationException(
                $"Finally Block = {block.Type} - Unable to find {targetMember}: {objectType}")));
    }

    return obj;
}
```

### The precedence chain — memorise this

```
   ┌──────────────────────────────────────────────────────────────────────────┐
   │  For each dependency of a block, in this order:                          │
   ├──────────────────────────────────────────────────────────────────────────┤
   │  0.  ExecuteArgumentOverrides[type]     (Execute params only)            │
   │        ↓ miss                                                            │
   │  1.  BlockOutput[type]                  a previous block returned it     │
   │        ↓ miss                                                            │
   │  2.  scope.ServiceProvider.GetService(type)      the container           │
   │        ↓ null                                                            │
   │  3.  for each interface of `type`: GetServices(iface)                    │
   │         .FirstOrDefault(o => o.GetType() == type)   reverse-lookup       │
   │        ↓ null                                                            │
   │  4.  record error → block fails                                          │
   └──────────────────────────────────────────────────────────────────────────┘
```

**Step 1 before step 2 is the crux of the whole framework.** A block's output *shadows* the container
for its type. If you register an `Account` instance and an earlier block returns an `Account`, later
blocks get the **block's** `Account`, not the registered one. That's the intended dataflow semantics —
and a real gotcha if you register something a block also produces.

**Step 3, the interface reverse-lookup**, exists so multiple implementations of one interface can be
distinguished by concrete type. Proven by the framework's own test:

```csharp
[Fact]
public void DiReturnsCorrectObjectWhenBlockAsksOneOfMultipleImplementations()
{
    TestCase tc = new TestBuilder()
        .AddDependencyService<IExampleDataInterface, OtherExampleImplementation>()
        .AddDependencyService<IExampleDataInterface, ExampleImplementation>()
        .AddTestBlock<IncorrectInterfaceBlock>()      // Execute(OtherExampleImplementation)
        .Build();
    tc.Execute();                                     // picks the right one by concrete type
}
```

Straight `GetService(typeof(OtherExampleImplementation))` returns null (only the interface is
registered). The loop asks for `GetServices(IExampleDataInterface)` — both implementations — and filters
by exact runtime type. Note the cost: this instantiates **every** registered implementation of that
interface to inspect its type.

### Two error messages, two meanings

| Message | Meaning |
|---|---|
| `Error attempting to activate {member}: {type}: {inner}` | Registered, but its own constructor threw or *its* dependencies were missing |
| `Unable to find {member}: {type}` | Not registered at all, and no block produced it |

The guard `if (obj is null && TestBlockException is null)` preserves the more specific first message.
`{targetMember}` is one of `"constructor argument"`, `"property"`, `"execute method argument"` — so the
error tells you *which channel* failed. (The author's own comment: *"Probably need to come up with a
better name than 'targetMember'."*)

Note the asymmetry: the guard checks `TestBlockException`, not `FinallyBlockExceptions`. In a finally
block that both fails to activate and is missing, you can get two appended exceptions.

---

## 8. The three injection channels

```csharp
public class MyBlock : TestBlock                     // ── channel 2: inherited writable `Log` property
{
    public MyBlock(IWebDriver driver) { … }          // ── channel 1: constructor  (0 or 1 ctor only)
    public MyHarness Harness { get; set; }           // ── channel 2: writable property
    public string ReadOnly => "x";                   //     get-only → SKIPPED entirely
    public MyDep Field;                              //     FIELD → NEVER INJECTED, no warning
    public Account Execute(AppInfoSettings i, Query q)  // ── channel 3: Execute parameters
    { … }
}
```

| Channel | Discovered as | Resolved by | Order in `Execute()` |
|---|---|---|---|
| Constructor | `Block.ConstructorParams` | DI (or `TryBuildBlock` → `ActivateObject` on fallback) | 1st (`TryGetBlock`) |
| Writable property | `Block.PropertyParams` (filtered by `CanWrite`) | `ActivateObject` | 2nd (`TrySetBlockProperties`) |
| `Execute` parameter | `Block.ExecuteParams` | override → `ActivateObject` | 3rd (`TryGetExecuteArguments`) |
| Field | *not discovered* | — | never |

**Which to use, and why Avista chose as it did:**

- **`Execute` parameters** for anything the step genuinely consumes. It's self-documenting: the
  signature *is* the contract, and it's the only channel that supports per-block argument overrides.
- **Writable properties on a shared base class** for cross-cutting infrastructure — Avista's
  `SeleniumTestBlock { MyAvistaHarness MyAvista; DriverHandler Driver; }`. 890 blocks get the harness
  and driver without repeating them in 890 signatures.
- **Constructors**: avoid. They trigger the `TryBuildBlock` fallback path when a parameter comes from
  block output, and only one public constructor is permitted. Avista uses zero of them.

---

## 9. Exception routing and the throw matrix

### Routing

```
                        ┌─────────────────────────┐
   a TEST block fails → │ TestBlockException      │  single value; loop BREAKs
                        └─────────────────────────┘
                        ┌─────────────────────────┐
 a FINALLY block fails →│ FinallyBlockExceptions  │  List<Exception>; loop CONTINUEs
                        └─────────────────────────┘
                   both routed through HandleFinallyBlock(block, testAction, finallyAction)
```

### The throw matrix (source-exact)

| `TestBlockException` | `ThrowOnFinallyBlockException` | `FinallyBlockExceptions.Any()` | Thrown | Message | `Passed` |
|---|---|---|---|---|---|
| null | — | false | *nothing* | — | `true` |
| **set** | `true` | false | `TestCaseException` | `"Test case failed."` (inner = block exception) | `false` |
| **set** | `false` | false | `TestCaseException` | `"Test case failed."` | `false` |
| **set** | `false` | true | `TestCaseException` | `"Test case failed."` — finally failures **swallowed** | `false` |
| **set** | `true` | true | `AggregateException` | `"Test case failed and finally blocks failed."` — **test exception inserted at index 0** | `false` |
| null | `true` | true | `AggregateException` | `"Test case succeeded, but one or more finally blocks failed."` | **`true`** |
| null | `false` | true | *nothing* | — | `true` |

All six rows are covered by the framework's own `FinallyExecutionTests`. Two rows deserve emphasis:

**Row 5 — `FinallyBlockExceptions.Insert(0, TestBlockException)`.** When both fail, the *test* failure is
inner exception **#0** of the `AggregateException`. So when you're triaging a nightly failure:

> Read `ex.InnerExceptions[0]` first — that's what actually broke. The rest is cleanup fallout.

**Row 6 — `Passed == true` while `Execute()` throws.** The XML doc says it plainly:

```
/// If a finally block fails and this property is true, the test case is still considered passed
/// internally, but most unit test frameworks will mark the test failed.
```

Cleanup failed, the test itself was fine, but xUnit marks it red — deliberately, because a leaked
membership or an undeleted payment is a real problem in a shared environment.

**Opting out** requires the two-step form, because `ThrowOnFinallyBlockException` lives on `TestCase`,
not `TestBuilder`:

```csharp
TestCase tc = new TestBuilder()… .Build();
tc.ThrowOnFinallyBlockException = false;
tc.Execute();
```

That's a deliberate friction point: you can't casually chain your way into ignoring teardown failures.

---

## 10. Lifetimes and isolation

**Correct statement of the model:**

| Thing | Registration | Effective lifetime |
|---|---|---|
| Every `AddDependency*` registration | `AddSingleton` | **one instance per test case** |
| Test blocks and finally blocks | `AddTransient` | fresh instance per block occurrence |
| `ITestCaseLogger` | `AddSingleton` | one per test case |
| `TestCase` itself | `AddSingleton` (in `Build()`) | one per test case |

Everything is a **singleton in a per-test-case container**. There is no `AddScoped` anywhere in the
library. The `CreateScope()` call in `Execute()` does not change dependency lifetimes — with only
singletons registered, the scope's job is to give the engine a `ServiceProvider` and a disposal boundary.

**Why the practical effect is "one browser per test":**

```
new TestBuilder()  →  its own private ServiceCollection
       ↓
   Build()          →  TestCase (also registered into that same collection)
       ↓
  Execute()         →  BuildServiceProvider()  ← a fresh provider, THIS test only
                       CreateScope()
                       AddSingleton<IWebDriver>(factory) resolved ONCE
                       → every block sees the same IWebDriver
                       scope.Dispose(); provider.Dispose()  → driver disposed
```

Isolation is structural: a different test method means a different `TestBuilder`, a different
`ServiceCollection`, a different provider. Nothing static, nothing shared. Compare with a traditional
suite where the driver is a field on a base class or, worse, a static.

**Laziness is the other half.** Because `AddDependencyService<T>(Func<IServiceProvider, object>)`
registers a *factory*, nothing is constructed until some block actually asks for `T`. Avista exploits
this directly: `GetAccountFromTurboQuery` → `PopulateAccount` → `CreateMembership` all run against
Oracle and REST APIs with **no browser process alive**. The first `NavigateToSignIn` triggers
`SelenateFactory.ChromeBrowser`, and Chrome starts then. If data setup fails, no browser was ever paid for.

**Disposal you get for free:** `ServiceProvider.Dispose()` disposes every singleton it created that
implements `IDisposable`. That's why Avista registers `PlaywrightFactory` as an *instance* with a
comment about ordering — it wants the provider to dispose it, in the right order relative to
`IPage`/`IBrowser`/`IBrowserContext`.

> **Caveat to state honestly:** an instance handed in via `AddDependencyInstance(obj)` was created by
> *you*, not the container. `Microsoft.Extensions.DependencyInjection` does **not** dispose instances it
> didn't create. So objects registered that way are your responsibility — which is why Avista's shared
> HTTP clients live on the xUnit `QueryUtilitiesFixture` (an `IDisposable` collection fixture) instead.

---

## 11. Logging

### The contract is deliberately tiny

```csharp
public interface ITestCaseLogger
{
    TestCase TestCase { get; }              // ctor-injected — the TestCase is in the container
    string? CurrentTestBlock { get; set; }  // the ENGINE writes this
    void Debug(string message);
    void Info(string message);
    void Critical(string message);
    void TestBlockInput(object input);
    void TestBlockOutput(object output);
}
```

### Every call the engine makes, in order

```
Execute()  ── Log.CurrentTestBlock = "N/A"
           ── Log.Info("Starting test case: {TestCaseName}")
  per block:
           ── Log.CurrentTestBlock = block.Type.ToString()          ← automatic attribution
           ── Log.Debug("Starting test block: {type}")   / "Starting finally block: {type}"
           ── Log.Debug("Attempting to activate test block: {type}")
           ── Log.Debug("Skipping property {prop}. No setter found.")        (per skipped property)
           ── Log.TestBlockInput(obj)                    (per injected property)
           ── Log.TestBlockInput(obj)                    (per execute argument)
           ── Log.Debug("Executing test block: {type}")
           ── Log.TestBlockOutput(output)                (if non-null return)
           ── Log.Debug("Test block completed successfully.")
           ── Log.Critical("Finally block failed: {last exception}")         (finally failures)
  end:
           ── Log.Info("Test case finished successfully.")  OR
              Log.Critical("Test case failed: {TestBlockException}")
```

> **The interview point:** a test block contains no logging code, yet the log shows which block ran, the
> JSON of everything injected into it, and the JSON of what it produced. **Observability is a property of
> the engine, not a discipline imposed on 890 block authors.** That is the single biggest day-to-day win
> over a hand-rolled suite.

`CurrentTestBlock` being a **settable property on the logger** rather than a parameter on every method
is the trick that keeps the interface at six methods.

### `DebugLogger` — the default

```csharp
public class DebugLogger : ITestCaseLogger
{
    public DebugLogger(TestCase testCase) { TestCase = testCase; }   // ctor injection from the container

    public void Debug(string m)    => LogToDebug($"{TestCase.TestMethodName} - {CurrentTestBlock} - Debug: {m}");
    public void Info(string m)     => LogToDebug($"{TestCase.TestMethodName} - {CurrentTestBlock} - Info: {m}");
    public void Critical(string m) => LogToDebug($"{TestCase.TestMethodName} - {CurrentTestBlock} - Error: {m}");

    public void TestBlockInput(object input)   => LogToDebug($"… - Input arguments: {Serialize(input)}");
    public void TestBlockOutput(object output) => LogToDebug($"… - Output returns: {Serialize(output)}");

    private void LogToDebug(object message) => System.Diagnostics.Debug.WriteLine(message);
```

Output goes to `Debug.WriteLine` — **the IDE Output window, and nowhere in a CI log**. That's exactly
why Avista always calls `.AddCSVLogger()` (NLog) or `.AddXunitLogger(XUnitOutput)`.

The serializer carries a battle scar worth quoting verbatim:

```csharp
// JsonSerializer.Serialize has some different throw behavior between versions.
// One version threw an exception that occurred on a property, which happened to be a Selenium WebDriverException.
// In this one specific case, catch all exceptions and move on to provide standard behavior to all package consumers.
// TL;DR: we don't want logging failures to interrupt the test run.
try { return JsonSerializer.Serialize(objectToParse, new JsonSerializerOptions { WriteIndented = true }); }
catch (Exception e)
{
    return $"Unable to serialize object {objectToParse.GetType()} to JSON. " +
           $"Mark the relevant property with the [{nameof(JsonIgnoreAttribute)}] attribute: {e}";
}
```

**Design principle: logging must never fail a test.** The catch-all is intentional (with an explicit
`#pragma warning disable CA1031`), and the message tells you the fix — `[JsonIgnore]`. Avista's
`LogToXUnit` adds the same defence more cheaply: `if (obj is IWebDriver) return "IWebDriver";`.

### Writing your own logger

```csharp
public class LogToXUnit : ITestCaseLogger
{
    public LogToXUnit(TestOutputHelper xunitOutput, TestCase tc) { … }   // both from the container
    public TestCase TestCase { get; }
    public string CurrentTestBlock { get; set; }
    …
}
// registration:
builder.AddLogger<LogToXUnit>()
       .AddDependencyInstance(xunitOutput);   // the logger's own ctor dependency
```

`AddLogger<T>()` calls `RemoveLogger()` first, so there is exactly one logger — call it last if two
places might set one. Its own constructor dependencies are resolved from the same container, so a
logger can depend on anything you registered.

---

## 12. Complete error-message catalogue

The framework's own test suite names them (`Tests/ErrorMessages.cs`):

```csharp
public const string ExecuteError                   = "there must be one and only one execute method";
public const string MissingInputError              = "unable to satisfy test block input";
public const string MismatchedExecuteOverrideError  = "unable to find corresponding execute parameter";
public const string TooManyExecuteOverridesError    = "too many execute overrides were provided";
public const string AlreadyAddedError               = "multiple execute argument overrides of the same type are not allowed";
```

### Build-time (phase 1)

| Condition | Exception | Accumulated? |
|---|---|---|
| 0 or ≥2 `Execute` methods | `InvalidOperationException` — *"There must be one and only one Execute method on a test block."* | **No — thrown immediately** |
| ≥2 public constructors | `InvalidOperationException` — *"TestFramework supports zero or one constructors on test blocks."* | **No — thrown immediately** |
| Duplicate override types | `ArgumentException` — *"Multiple execute argument overrides of the same type are not allowed: {type}"* | Yes |
| More overrides than `Execute` params | `ArgumentException` — *"Too many execute overrides were provided…"* | Yes |
| Override type ≠ any `Execute` param | `ArgumentException` — *"Unable to find corresponding Execute parameter for override argument {kv}"* | Yes |
| A dependency is neither registered nor produced earlier | `InvalidOperationException` — *"TestBlock: {type} - Unable to satisfy test block input: {inputType}."* | Yes |
| `AddDependencyInstance(null)` | `ArgumentNullException` | **No — immediate** |
| Any accumulated errors at `Build()` | `AggregateException` wrapping all of them | — |

### Run-time (phase 2)

| Condition | Recorded exception |
|---|---|
| `GetService(blockType)` returns null | `InvalidOperationException` — *"Unable to find test block: {type}"* / *"Unable to find finally block: {type}"* |
| Dependency registered but failed to construct | *"Test Block - {block} - Error attempting to activate {member}: {type}: {inner}"* |
| Dependency absent at run time (2nd-level) | *"Test Block - {block} - Unable to find {member}: {type}"* |
| Block's `Execute` threw | `TargetInvocationException.InnerException` (unwrapped — your real assertion failure) |
| Argument count mismatch | `TargetParameterCountException` + `Data["AdditionalInfo"]` = *"Test block failed: Mismatched count between Execute method arguments and supplied dependencies."* |
| `TryRunBlock` failed with nothing recorded | *"Unknown error occurred while running test block {block}. Please file an issue: …"* |

### The `{targetMember}` values

`"constructor argument"` · `"property"` · `"execute method argument"` — the error tells you which
injection channel failed, which is usually enough to fix it without a debugger.

---

## 13. First-level vs second-level dependencies

The most important comment in the entire codebase, verbatim from `TestCase.cs`:

```
// Notes for documentation:
// ... First level dependencies should be validated at build time.
// ... Second level dependencies are not and can fail.
// ... This mainly affects objects returned by test blocks.
// ... Best practice is to add as much as possible via AddDependency methods and *only* return items
//     from test blocks that *have* to be.
// ... E.G. this is fine:
// ... ... TestBlock1 - returns bool
// ... ... TestBlock2 - needs bool
// ... This starts to get problematic and requires extra attention to ensure it's absolutely necessary:
// ... ... TestBlock1 - returns bool
// ... ... TestBlock2 - needs ObjectA which needs bool
```

**What this actually means:**

```
FIRST-LEVEL  = the types a block directly declares (ctor params, writable props, Execute params).
               ✅ Validated by Build(). Failure = fast, precise, pre-browser.

SECOND-LEVEL = the dependencies of those dependencies.
               ❌ NOT validated. `CheckContainerForFirstLevelDependency` only asks
                  "is this exact type registered or produced?" — never "can it be constructed?"
               Failure = at run time, inside ActivateObject, as
                  "Error attempting to activate …: {inner}".
```

The framework's own test data demonstrates it precisely:

```csharp
public class AlwaysThrow      { public AlwaysThrow() => throw new InvalidOperationException("Oops"); }
public class SomeDependency   { public SomeDependency(AlwaysThrow alwaysThrow) { … } }
public class SomeTestBlock : ITestBlock { public bool Execute(SomeDependency dep) { … } }
```

`SomeDependency` is registered, so `Build()` passes. At run time its constructor needs `AlwaysThrow`,
whose constructor throws — surfacing as *"Error attempting to activate execute method argument:
SomeDependency: …"*.

**The practical rule** (and it's why Avista's `TestBuilderExtensions` looks the way it does): put as much
as possible in the container via `AddDependency*`, and return from a block only what the block genuinely
*produces* — an account it found, credentials it created, a response it received. Never return something
merely so a later object can be constructed from it.

Avista follows this: blocks return `Account`, `MyAvistaCredentials`, `AuthResponse` — data artifacts.
Infrastructure (`Membership`, `TurboQuery`, `ManageWallet`, `IWebDriver`, harnesses) is always
registered, never returned.

---

## 14. Version drift

| | This source clone | 2.0.0-beta-8 binary (in `Selenium/**/bin`) | 2.1.0 (referenced by `PWR`) |
|---|---|---|---|
| `ExecuteTestCase()` | **absent** | present | present |
| `AddAsyncTestBlock<T>()` | **absent** | absent | **present** (used 19× in `Tests/`) |
| `AddAsyncFinallyBlock<T>()` | **absent** | absent | **present** (used in `TestBuilderExtensions`) |
| DI package | 7.0.0 | 6.0.0 (per Avista's csproj) | 9.0.5 (per Avista's csproj) |

Two verifiable consequences:

1. **The repo's own `ExampleTests` project does not compile against this library source.** It calls
   `.ExecuteTestCase()` (removed here) and does this:
   ```csharp
   .AddTestBlock<TestBlocks.RegisterAndReturnNewAccount>("NewTester", "McTest")   // two strings!
   ```
   Two `string` overrides collide on `Dictionary<Type, object>` → `AlreadyAddedError` at `Build()`.
   The library's *unit* tests assert exactly that failure
   (`BuildWithDuplicateExecuteOverridesThrowsAggregateException`). So the sample is stale relative to
   the library — a nice demonstration of how sharp the type-as-key constraint is.

2. **Async is genuinely new in 2.1.0, not a wrapper.** In the 2.0.x engine, `TryRunBlock` does
   `ExecuteMethod.Invoke(...)` and stores whatever comes back. An `async Task Execute()` returns a
   `Task` that is **never awaited** — the block "succeeds" the instant the task is created, and a `Task`
   lands in `BlockOutput` keyed by `Task`. Playwright's API is async-only, so Avista's `PWR` project
   *had* to move to 2.1.0 before it could write `PlaywrightTestBlock`s. That's the whole reason for the
   upgrade.

> When asked "which version are you on?", the safe answer is: *"The Selenium project pinned
> 2.0.0-beta-8; the Playwright project moved to 2.1.0 specifically for `AddAsyncTestBlock`, because the
> 2.0 engine invokes `Execute` reflectively without awaiting a returned `Task`."*

---

## 15. Design critique

Interviewers rate "can you critique what you use" very highly. All of these are read from source.

### Real defects

| # | Where | Issue |
|---|---|---|
| 1 | `CheckContainerForFirstLevelDependency` | `if (type is ITestCaseLogger) return;` — `type` is a `System.Type`; always false. Dead code. |
| 2 | same method | `outputs.FirstOrDefault(o => o == type \|\| o == type)` — duplicated clause. |
| 3 | `GatherDependencies` | `constructors[0]` indexed without a length check. A block whose only constructor is non-public → `IndexOutOfRangeException` instead of a clear message. |
| 4 | `TryGetBlock` | `blockInstance = new object()` on failure, so the `out` param is never null but is meaningless. The author's own comment questions this. |
| 5 | `TryBuildBlock` | Returns `true` even when `Activator.CreateInstance` yields null; the caller ignores the return value (`_ =`) and relies on the `out` param. |
| 6 | `ActivateObject` | The "don't override" guard checks only `TestBlockException`, so a finally block can accumulate two exceptions for one dependency. |
| 7 | `TestCase` | `Execute()` doesn't reset `BlockOutput`/`TestBlockException`/`FinallyBlockExceptions`, so calling it twice is unsound. Nothing prevents it. |
| 8 | `TestCase.Passed` | `public bool Passed { get; set; }` — a public setter on a result flag. Callers can lie about the outcome. |

### Design smells (with the author's own comments)

| Where | The author's comment |
|---|---|
| End of `Execute()` | *"This seems... gross. Revisit after sleeping. Maybe call out in a code review."* — the three-branch throw matrix |
| `CheckForITestLogger` | *"Type checking every single time we find no dependency seems a bit inefficient. Call this out specifically in a code review."* |
| `Build()` | *"Probably need to profile all of this for performance at some point. Need to make sure if we're running hundreds or thousands of tests that we're not adding significant amount of time to that."* |
| `GatherDependencies` | *"Currently do not support Fields. Should we check for them anyway at least to throw?"* |
| `ActivateObject` | *"Probably need to come up with a better name than 'targetMember'."* |
| `TryGetBlock` | *"Does it make sense for testBlock to be nullable? … Might be worth setting testBlock to be non-nullable and use temp vars"* |
| `TestCase` props | *"Switch to get; init; when this can be updated to .net5 — Maybe target .net5 support for v3?"* |

> Quoting one or two of these shows you read the source rather than the README. The `"This seems...
> gross"` comment sits directly above the throw matrix — the exact code you'd be explaining anyway.

### Architectural trade-offs

| Trade-off | Consequence | Mitigation |
|---|---|---|
| **`Dictionary<Type, object>` for both `BlockOutput` and overrides** | Type *is* the identity. Two `string`s in one pipeline is impossible; two `bool`s is impossible | Purpose-built model types (`ReturnModel`, `AlwaysOnModel`, `ScreenshotModel`) |
| **Reflection-driven wiring** | "Find usages" can't show you the dataflow; no compile-time link from producer to consumer | `Build()` validation + `TestBlockInput`/`TestBlockOutput` logging |
| **Convention `Execute`** | No overloads; a base-class `Execute` plus a derived one is a hard error | One class per step, verb-named |
| **All singletons** | No way to get a fresh dependency mid-test | Return a new instance from a block instead |
| **Only first-level validation** | 2nd-level failures still happen at run time | Documented best practice: register, don't return, infrastructure |
| **Every writable property must resolve** | A stray public setter fails the block | Keep block base classes minimal; get-only for computed props |
| **No async in 2.0.x** | `Task` silently unawaited | 2.1.0's `AddAsyncTestBlock` |
| **`TestCase` is single-use** | Re-`Execute()` misbehaves | Build one per test method |
| **`AddDependencyInstance` objects aren't disposed** | Container disposes only what it created | Own their lifetime elsewhere (xUnit fixtures) |

### What I'd change first

1. Make `Passed` `{ get; private set; }` and reset engine state at the top of `Execute()` (defects 7–8).
2. Delete the dead `type is ITestCaseLogger` branch and fix the duplicated predicate (defects 1–2).
3. Guard `constructors[0]` with a clear message for non-public constructors (defect 3).
4. Detect public fields in `GatherDependencies` and throw — the author already asked for this. Silent
   non-injection is the worst possible behaviour.
5. Add a keyed-dependency option (`AddDependencyInstance("name", value)` / `[FromKey("name")]`) so two
   `string`s become expressible. This is the single biggest usability limitation.

---

## 16. Patterns and principles in the implementation

| Pattern | Where in the source |
|---|---|
| **Builder (fluent, two-phase)** | `TestBuilder` accumulates → `Build()` validates → `TestCase` executes |
| **Command** | Every test block: one uniform `Execute`, parameterised, reusable |
| **Pipeline / Chain of Responsibility (linear)** | `foreach (var tb in TestBlocks)` with `break` on failure |
| **Blackboard / type-keyed bus** | `Dictionary<Type, object> BlockOutput` — producers publish, consumers subscribe by type |
| **Dependency Injection, all three flavours** | `ConstructorParams`, `PropertyParams`, `ExecuteParams` |
| **Service Locator (bounded)** | `ActivateObject` calls `GetService` — confined to the engine, never exposed to blocks |
| **Abstract Factory / factory delegate** | `AddDependencyService<T>(Func<IServiceProvider, object>)` — the laziness mechanism |
| **Strategy** | `ITestCaseLogger` — `AddLogger<T>()` swaps the whole logging strategy |
| **Template Method** | `TestBlock` base supplies `Log`; consumers add `Execute` |
| **Null Object / optional collaborator** | `Log?.` everywhere + `RemoveLogger()` + `CheckForITestLogger` |
| **Observer (fixed hooks)** | `TestBlockInput` / `TestBlockOutput` / `CurrentTestBlock` — engine notifies, blocks stay ignorant |
| **Convention over Configuration** | `FindExecuteMethod` matching on the name `"EXECUTE"` |
| **Compiler-assisted metadata** | `[CallerMemberName]` on the `TestBuilder` constructor |
| **Reflection cache** | `Block` populated once at `Build()`, replayed at `Execute()` |
| **Try-Parse idiom** | `TryGetBlock`, `TryBuildBlock`, `TrySetBlockProperties`, `TryGetExecuteArguments`, `TryRunBlock` — bool + `out`, no exceptions for control flow |
| **Branch-free duplication removal** | `HandleFinallyBlock(block, testAction, finallyAction)` — one engine, two routings |

**Principles:**

- **SRP** — `TestBuilder` = registration/validation; `TestCase` = execution; `Block` = metadata;
  `DebugLogger` = output. Four responsibilities, four types.
- **OCP** — new behaviour = new block or new logger. The engine never changes.
- **DIP** — the engine depends on `ITestBlock` and `ITestCaseLogger`, never on a concrete block.
- **Fail fast, fail informatively** — validate before side effects; aggregate every problem;
  unwrap `TargetInvocationException` so real errors surface.
- **Never let infrastructure break the test** — `Log?.`, catch-all in `Serialize`, defensive
  "Unknown error… file an issue".

---

## 17. Whiteboard diagrams

### The two phases

```mermaid
graph TD
    subgraph P1["PHASE 1 — BUILD (pure reflection, no side effects)"]
        A["new TestBuilder()<br/>[CallerMemberName] → TestMethodName<br/>AddLogger&lt;DebugLogger&gt;()"]
        B["AddDependency* → Services.AddSingleton(...)"]
        C["AddTestBlock&lt;T&gt; / AddFinallyBlock&lt;T&gt;<br/>Services.AddTransient(T)<br/>FindExecuteMethod(T)<br/>args → ExecuteArgumentOverrides"]
        D["Build()"]
        E["Services.AddSingleton(testCase)"]
        F["for each Block: GatherDependencies<br/>inputs = ctorParams ∪ writableProps ∪ executeParams<br/>minus matched overrides"]
        G["CheckContainerForFirstLevelDependency<br/>Services? → outputs? → error"]
        H["outputs.Add(returnType) — AFTER checks<br/>⇒ ORDER MATTERS"]
        I{"ValidationExceptions<br/>empty?"}
        J["throw AggregateException(all)"]
        K["TestCase"]
        A --> B --> C --> D --> E --> F --> G --> H --> I
        I -- no --> J
        I -- yes --> K
    end

    subgraph P2["PHASE 2 — EXECUTE (touches the SUT)"]
        L["BuildServiceProvider()<br/>CreateScope()  ← one per test case"]
        M["Log = GetService&lt;ITestCaseLogger&gt;()"]
        N["for each TestBlock"]
        O["TryGetBlock → GetService(blockType)<br/>catch InvalidOperationException → TryBuildBlock"]
        P["TrySetBlockProperties (writable only)"]
        Q["TryGetExecuteArguments<br/>override → BlockOutput → DI → iface reverse-lookup"]
        R["TryRunBlock → ExecuteMethod.Invoke"]
        S["output != null?<br/>BlockOutput[runtimeType] = output"]
        T{"failed?"}
        U["TestBlockException = inner<br/>BREAK"]
        V["for each FinallyBlock<br/>same 4 steps, CONTINUE on failure<br/>→ FinallyBlockExceptions"]
        W["Passed = TestBlockException is null"]
        X["scope.Dispose(); services.Dispose()<br/>← browsers/clients torn down"]
        Y["throw matrix:<br/>TestCaseException | AggregateException | nothing"]
        K --> L --> M --> N --> O --> P --> Q --> R --> S --> T
        T -- yes --> U --> V
        T -- no --> N
        N --> V --> W --> X --> Y
    end
```

### The resolution funnel (draw this one)

```
   Block needs a value of type T
                │
                ▼
   ┌────────────────────────────────┐
   │ 0. ExecuteArgumentOverrides[T] │  only for Execute params
   └──────────┬─────────────────────┘  from AddTestBlock<B>(value)
              │ miss
              ▼
   ┌────────────────────────────────┐
   │ 1. BlockOutput[T]              │  ← SHADOWS the container
   └──────────┬─────────────────────┘     a previous block's return value
              │ miss
              ▼
   ┌────────────────────────────────┐
   │ 2. ServiceProvider.GetService  │  AddDependency* registrations
   └──────────┬─────────────────────┘  (all singletons)
              │ null
              ▼
   ┌────────────────────────────────┐
   │ 3. foreach iface in T:         │  registered as interface,
   │      GetServices(iface)        │  requested as concrete type
   │      .First(o => o.GetType()==T)│
   └──────────┬─────────────────────┘
              │ null
              ▼
   "Unable to find {constructor argument|property|execute method argument}: T"
   → block fails → TestBlockException (or FinallyBlockExceptions)
```

### Dataflow through a real Avista pipeline

```
 REGISTERED (singletons, lazy):  AppInfoSettings · TurboQuery · Query · Membership
                                 IWebDriver(factory) · MyAvistaHarness · DriverHandler · ReturnModel
 ───────────────────────────────────────────────────────────────────────────────────────
 BlockOutput:  {}
   GetAccountFromTurboQuery(AppInfoSettings, TurboQuery, Query) ─→ Account
 BlockOutput:  { Account }
   PopulateAccount(AppInfoSettings, Account) ─→ Account            (REPLACES: last-writer-wins)
 BlockOutput:  { Account' }
   CreateMembership(AppInfoSettings, Account, Membership) ─→ MyAvistaCredentials
 BlockOutput:  { Account', MyAvistaCredentials }
   NavigateToSignIn(AppInfoSettings, ReturnModel) ─→ void          ← first touch of IWebDriver
 BlockOutput:  { Account', MyAvistaCredentials }                      ⇒ CHROME LAUNCHES HERE
   SignIn(MyAvistaCredentials, ReturnModel) ─→ void
   VerifyUiElements(...) ─→ void
 ───────────────────────────────────────────────────────────────────────────────────────
 [finally] DeleteMembership(MyAvistaCredentials, Membership, Account) ─→ void
 [finally] UploadCSVLoggerFile(TestCase, AppInfoSettings) ─→ void   ← TestCase from the container
 ───────────────────────────────────────────────────────────────────────────────────────
 scope.Dispose() → provider.Dispose() → Chrome closed, clients disposed → throw matrix
```

---

## 18. Interview Q&A — deep internals

**Q1. How does the framework know what a test block needs?**
`Build()` reflects the block type once and caches four things on an internal `Block` record:
`ConstructorParams`, `PropertyParams` (all public properties), `ExecuteParams`, and the `ExecuteMethod`
itself found by `FindExecuteMethod` — which matches on the *name* `"EXECUTE"`, case-insensitively, and
requires exactly one. The declared dependency set is the union of constructor parameter types, writable
property types, and `Execute` parameter types.

**Q2. Why must there be exactly one `Execute` method?**
Because the method's signature *is* the dependency contract. With zero, there's nothing to run; with
two, the framework can't know which parameter list to satisfy. The code comment says it: it throws
immediately rather than accumulating, because *"we don't have any reasonable assurance what the
dependencies should be"* — continuing would emit misleading errors.

**Q3. Walk me through the resolution order for a dependency.**
Four levels. For an `Execute` parameter, first `Block.ExecuteArgumentOverrides[type]` — the literal you
passed to `AddTestBlock<T>(value)`. Then `ActivateObject`: `BlockOutput[type]` (a previous block's
return value) **before** the container, so block output shadows registrations. Then
`scope.ServiceProvider.GetService(type)`. Then a reverse-lookup — iterate `type.GetInterfaces()`, call
`GetServices(iface)`, and pick the one whose runtime type matches exactly, which lets a block ask for a
concrete type when only the interface was registered. If all four miss, the block fails with
"Unable to find {channel}: {type}".

**Q4. How does data flow between blocks?**
`TestCase` holds `private Dictionary<Type, object> BlockOutput`. After a successful invoke,
`TryRunBlock` does `if (output is not null) { Log.TestBlockOutput(output);
BlockOutput.Remove(output.GetType()); BlockOutput.Add(output.GetType(), output); }`. Keyed by the
**runtime** type, last-writer-wins. So `GetAccountFromTurboQuery` returning `Account` satisfies
`PopulateAccount(AppInfoSettings, Account)` with no wiring, and `PopulateAccount` returning `Account`
replaces it for everything downstream.

**Q5. What happens if a block returns `null`?**
Nothing is published — `TryRunBlock` guards with `if (output is not null)`. Downstream it's
indistinguishable from a `void` block, so the next consumer fails with "Unable to find execute method
argument: {T}". A genuinely non-obvious failure mode.

**Q6. Why is there a `TryBuildBlock` fallback if you already have a DI container?**
Because the container knows nothing about `BlockOutput`. If a block takes a *constructor* parameter whose
value came from an earlier block's return value, `GetService(blockType)` throws
`InvalidOperationException`. `TryGetBlock` catches exactly that, logs
*"Unable to activate from DI service, attempting to re-build block"*, and calls `TryBuildBlock`, which
resolves each constructor parameter through `ActivateObject` — the resolver that *does* check
`BlockOutput` — and then calls `Activator.CreateInstance` with `BindingFlags.OptionalParamBinding`.
It's the bridge between the container's world and the pipeline's world.

**Q7. What are the actual lifetimes?**
Everything registered via `AddDependency*` is `AddSingleton`; test blocks are `AddTransient`; the
`TestCase` itself is registered as a singleton inside `Build()`. There is no `AddScoped` in the library.
Isolation doesn't come from scoping — it comes from each `TestBuilder` owning a private
`ServiceCollection` and `Execute()` calling `BuildServiceProvider()` per test case. So "singleton" means
"one per test case," which is exactly why all blocks share one browser and different tests never do.

**Q8. Then why call `CreateScope()` at all?**
It gives the engine an `IServiceProvider` and a disposal boundary, and it means the library would keep
working if scoped registrations were introduced later. With only singletons registered it doesn't change
any lifetime. The real cleanup is `services.Dispose()` immediately after, which disposes every
`IDisposable` singleton the container created — browsers, HTTP clients, the Playwright factory.

**Q9. When exactly does the browser launch?**
On first resolution of `IWebDriver`, because it's registered as a factory delegate
(`AddDependencyService<IWebDriver>(sp => …)`) rather than an instance. In Avista's pipelines the first
three blocks only touch Oracle and REST, so Chrome starts at `NavigateToSignIn`. If data setup fails,
no browser was ever created.

**Q10. What's validated at build time and what isn't?**
First-level only — the exact types a block declares. `CheckContainerForFirstLevelDependency` asks "is
this type registered (by `ServiceType` **or** `ImplementationType`), or produced by an earlier block?"
It never asks "can it actually be constructed?" So second-level dependencies fail at run time as
"Error attempting to activate …". The source documents this and gives the best-practice rule: register
infrastructure via `AddDependency*`; return from blocks only what the block genuinely produces.

**Q11. Why is validation order-sensitive?**
`GatherDependencies` appends the block's return type to the shared `outputs` list **after** checking
that block's inputs. So a block can't satisfy itself, and a producer must be registered before its
consumer. The framework's own test `BuildWithExecuteOverrideOutOfOrderReturnThrowsAggregateException`
asserts that a producer added *after* its consumer yields validation errors — build-time validation and
runtime behaviour agree exactly.

**Q12. Why can't I pass two strings to one block?**
`ExecuteArgumentOverrides` is `Dictionary<Type, object>`, populated with `a.GetType()` as the key. Two
`string` arguments collide, and `CreateBlock` records *"Multiple execute argument overrides of the same
type are not allowed"*. The library's own `ExampleTests` project still does
`AddTestBlock<RegisterAndReturnNewAccount>("NewTester", "McTest")` and would now fail to build — the
sample is stale. In practice you introduce a small model type, which is why Avista has `ReturnModel`,
`AlwaysOnModel`, `ScreenshotModel` instead of loose primitives.

**Q13. How are teardown blocks different from test blocks?**
Only `Block.IsFinallyBlock` and which list they're in. Identical activation, identical injection — which
is *why* a finally block can consume artifacts earlier blocks produced (`outputs` is shared across both
loops during validation, and `BlockOutput` across both loops at run time). Two behavioural differences:
the test loop `break`s on failure while the finally loop `continue`s, and failures route to
`FinallyBlockExceptions` rather than `TestBlockException` — both via the nine-line
`HandleFinallyBlock(block, testAction, finallyAction)` helper.

**Q14. Give me the throw matrix.**
Test passes, no finally failures → nothing. Test fails, no finally failures → `TestCaseException("Test
case failed.")` with the block exception as inner. Test fails *and* finally blocks fail, with
`ThrowOnFinallyBlockException` true (the default) → the test exception is `Insert(0, …)`-ed into the
finally list and an `AggregateException("Test case failed and finally blocks failed.")` is thrown — so
`InnerExceptions[0]` is always the real failure. Test passes but a finally block fails →
`AggregateException("Test case succeeded, but one or more finally blocks failed.")`, and note
`Passed` stays `true` even though xUnit marks it red. Setting
`ThrowOnFinallyBlockException = false` on the `TestCase` swallows the finally failures.

**Q15. Why does `Passed` stay true when a finally block fails?**
Because the test's *assertions* all succeeded — only cleanup failed. The XML doc says the property stays
true internally but "most unit test frameworks will mark the test failed", which is deliberate: in a
shared environment a leaked membership or an undeleted payment is a real problem, so `Execute()` still
throws.

**Q16. How does a block's assertion failure reach xUnit intact?**
`Execute` is called via `MethodBase.Invoke`, so anything it throws is wrapped in
`TargetInvocationException`. `TryRunBlock` catches that and records `ex.InnerException` — the unwrapped
original. Without that single line, every failure would surface as a reflection wrapper and diagnosis
would be miserable.

**Q17. What does `[CallerMemberName]` buy you?**
`TestBuilder([CallerMemberName] string? testMethodName = null)` means the *compiler* substitutes the
calling method's name, so `new TestBuilder()` inside `AlwaysOnVerifyUi()` yields
`TestMethodName == "AlwaysOnVerifyUi"` at zero runtime cost. That name flows into every log line, and —
because `Build()` also does `Services.AddSingleton(testCase)` — any block or factory can resolve
`TestCase` and use it; Avista's `PlaywrightFactory` names its trace zip from `TestMethodName`.

**Q18. How would you add a custom logger?**
Implement `ITestCaseLogger` (six methods plus `TestCase` and `CurrentTestBlock`), take whatever you need
in its constructor — it's resolved from the same container — and call `AddLogger<T>()`. That internally
calls `RemoveLogger()` first, so there's always exactly one. Avista has two: `LogToXUnit` (to
`ITestOutputHelper`, with `AddDependencyInstance(xunitOutput)` for its constructor) and
`MultiTargetLogger` (NLog CSV plus per-domain supplemental logs).

**Q19. What's the one design constraint you'd change?**
Type-as-identity. Both `BlockOutput` and `ExecuteArgumentOverrides` are keyed by `Type`, so two values
of the same type can't coexist in one pipeline. Everything else follows from it: the invented model
types, the "no two strings" rule, and the fact that block output silently shadows a registered instance
of the same type. I'd add keyed dependencies — the DI container has supported keyed services since .NET 8.

**Q20. Where would you look first if a block fails to activate?**
The `{targetMember}` token in the message, which is `"constructor argument"`, `"property"`, or
`"execute method argument"` — it tells you the channel. Then which of the two messages: *"Unable to
find"* means nothing is registered and no block produced it; *"Error attempting to activate"* means it
*was* registered but its own construction threw — a second-level dependency problem that build-time
validation cannot catch.

**Q21. Any gotcha with properties on blocks?**
Yes, and it bites people. `TrySetBlockProperties` iterates **every public writable property** and
`return false` — failing the whole block — if any can't be resolved, even one `Execute` never reads. So
adding a convenience `public string Foo { get; set; }` to a block makes every test using it require a
registered `string`. Get-only properties are skipped entirely, with a `Log.Debug("Skipping property …
No setter found.")`. That's why Avista's `MultiTargetLog` is expression-bodied and get-only. Public
*fields* are never injected at all and produce no warning — the author's comment even asks whether they
should throw.

**Q22. What are the biggest weaknesses of this framework?**
Type-as-key. Reflection-driven wiring, so IDE navigation can't show the dataflow. Only first-level
validation. Every writable property being a hard dependency. `TestCase` isn't re-entrant — `Execute()`
never resets `BlockOutput` or the exception fields, and `Passed` has a public setter. And in 2.0.x
there's no async support at all: `Execute` returning `Task` isn't awaited, so the block "passes"
instantly and a `Task` object lands in `BlockOutput`. That's exactly what 2.1.0's `AddAsyncTestBlock`
fixes and why the Playwright migration required the upgrade.

**Q23. Is the reflection a performance problem?**
Reflection happens once per block at `Build()` and is cached on `Block`; execution only does
`GetService`, dictionary lookups, `PropertyInfo.SetValue` and one `MethodInfo.Invoke` per block —
microseconds against browser actions measured in hundreds of milliseconds. The author flags it as
unprofiled: *"Probably need to profile all of this… if we're running hundreds or thousands of tests."*
The one genuinely superlinear piece is the interface reverse-lookup in `ActivateObject`, which
instantiates every registered implementation of an interface to find a type match.

**Q24. How is this different from just using xUnit with helper methods?**
Helper methods give you reuse but not a contract. Here, a step declares its inputs and outputs as types,
so the framework can *prove* the pipeline is wireable before touching the system under test, pipe data
between steps with no glue code, guarantee teardown runs with access to what setup produced, and log
every step's inputs and outputs without any block containing logging code. You trade compile-time
navigability for validated composition and free observability.

**Q25. Summarise the engine in five sentences.**
`TestBuilder` accumulates a private `ServiceCollection` plus an ordered list of `Block` metadata, and
`Build()` reflects each block, proves every first-level dependency is satisfiable by the container or an
earlier block's return type, and throws one `AggregateException` listing every problem. `Execute()`
builds a provider, creates one scope for the whole test case, resolves the logger, and for each block
runs activate → property-inject → build-arguments → invoke, publishing each non-null return value into
`Dictionary<Type, object> BlockOutput` where later blocks find it ahead of the container. The test-block
loop breaks on first failure; the finally-block loop always runs every block and collects its own
exception list. Then the scope and provider are disposed — tearing down browsers and clients — and only
afterwards does it throw: `TestCaseException` for a plain failure, or `AggregateException` when
teardown also failed, with the real failure at index 0. The whole thing is 911 lines.

---

## 19. The 3-minute whiteboard script

Draw and narrate in this order. It fits on one board.

```
①  Two phases           BUILD (reflect + validate, no side effects)
                        EXECUTE (container + run + teardown + throw)

②  Registration         new TestBuilder()            ← [CallerMemberName] → TestMethodName
                        AddDependency*  → private ServiceCollection, all AddSingleton
                        AddTestBlock<T> → AddTransient(T) + FindExecuteMethod("EXECUTE")
                        args            → ExecuteArgumentOverrides : Dictionary<Type,object>

③  Build()              Services.AddSingleton(testCase)      ← TestCase is injectable
                        per block: inputs = ctor ∪ writableProps ∪ executeParams
                                   minus matched overrides
                                   check: container? → earlier outputs? → ERROR
                        outputs.Add(returnType) AFTER checks ⇒ ORDER MATTERS
                        throw AggregateException(ALL problems)

④  Execute()            BuildServiceProvider → CreateScope (one per test case)
                        Log = GetService<ITestCaseLogger>()
                        per block:  TryGetBlock → TrySetBlockProperties
                                  → TryGetExecuteArguments → TryRunBlock
                        BlockOutput[output.GetType()] = output   ← last-writer-wins

⑤  Resolution funnel    override → BlockOutput → DI → interface reverse-lookup → error
                        (BlockOutput SHADOWS the container — that's the dataflow)

⑥  Failure handling     test blocks: BREAK  → TestBlockException (one)
                        finally blocks: CONTINUE → FinallyBlockExceptions (many)
                        Passed = TestBlockException is null
                        dispose scope + provider  ← browsers die here
                        THEN throw:
                          fail only              → TestCaseException("Test case failed.")
                          fail + finally fail    → AggregateException, real failure at [0]
                          pass + finally fail    → AggregateException, Passed stays true

⑦  The one-line summary "Type-keyed dataflow over a per-test DI container,
                         validated before anything touches the app."
```

**Then land the punchline:** *"890 blocks compose into 722 tests. New test = new composition, usually
zero new code. And because the engine mediates every step, the log names the failing block and contains
the JSON of everything that flowed in and out — no block author wrote a line of logging."*
