# Coding Principles

## Part 1: Foundational Principles

These are the high-level philosophies that guide all design decisions. When principles conflict, higher-ranked ones usually beat lower-ranked ones.

### KISS (Keep It Simple, Stupid)

Most systems work best if kept simple rather than made complex.

- Less code takes less time to write, has fewer bugs, and is easier to modify.
- Perfection is reached not when there is nothing left to add, but when there is nothing left to take away.
- Simplicity is the ultimate sophistication.

### YAGNI (You Aren't Gonna Need It)

Don't implement something until it is necessary.

- Work done for a hypothetical future feature is effort lost from what's needed now.
- Leads to code bloat — the software becomes larger and more complicated.
- Implement things when you actually need them, never when you merely foresee that you might.

**Related**: Do The Simplest Thing That Could Possibly Work. Ask yourself this question. Real progress comes from solving the actual problem, not building for hypothetical futures.

### DRY (Don't Repeat Yourself)

Every piece of knowledge must have a single, unambiguous, authoritative representation within a system.

- Duplication leads to maintenance nightmares, poor factoring, and logical contradictions.
- A modification of any single element should not require changes in other unrelated elements.
- **Rule of Three**: Write it twice (WET = Write Everything Twice). On the third occurrence, refactor into an abstraction. Premature abstraction is more harmful than duplication.

### Separation of Concerns

Separate a program into distinct sections, each addressing a separate concern. Changing the UI should not require changing business logic, and vice versa.

> "The only available technique for effective ordering of one's thoughts." — Edsger W. Dijkstra, 1974

### Code For The Maintainer

Maintenance is by far the most expensive phase of any project.

- Always code as if the person who ends up maintaining your code is a violent psychopath who knows where you live.
- Write code and comments so that someone a few notches junior can read it with pleasure and learn from it.
- Apply the Principle of Least Astonishment. Don't make me think.

### Avoid Premature Optimization

> "We should forget about small efficiencies, say about 97% of the time: premature optimization is the root of all evil." — Donald Knuth

- It's unknown upfront where the bottlenecks will be.
- Optimized code is harder to read and maintain.
- **Make it work → make it right → make it fast**. In that order, and only after profiling confirms a bottleneck.

### Optimize for Deletion

Code should be optimized for change. Code that's easy to delete is easy to replace.

- Don't try to predict future changes — focus on deletable, rewriteable code.
- High modularity, low coupling, and SRP all increase deletability.
- **Write code that is easy to delete, not easy to extend.**

### Boy Scout Rule

Leave the codebase cleaner than you found it.

- With each commit, ensure the code quality does not degrade. Technical debt is resisted by continuous refactoring, no matter how small.
- Any time you see code that isn't as clear as it should be, fix it right there and then.

---

## Part 2: Design Principles

### Composition Over Inheritance

Both composition and inheritance solve the same problem: **code reuse**. They're just two different strategies.

**Inheritance**: "I am everything you are plus a little more."
**Composition**: "I have a thing."

#### Why inheritance is fragile

Every time you put behavior in a parent class, you make a prediction about what all future children will need. When a new requirement proves that prediction wrong, the hierarchy fights you.

**Example**: An `Order` base class has `ship()` and `track()`. This works for `StandardOrder`, `ExpressOrder`, and `InternationalOrder`. Then `DigitalOrder` arrives — there's nothing to ship. You're forced to implement `ship()` as a no-op. You restructure the hierarchy, introduce middle layers, and refactor code that was perfectly fine. Inheritance is like gluing parts together: everything is fused. Change is the enemy of deep inheritance hierarchies.

#### What composition looks like

Strip the class down to pure data. Move behavior into separate classes that take the data as a parameter.

```python
# Inheritance — forced to implement meaningless methods
class DigitalOrder(Order):
    def ship(self):
        raise NotImplementedError("Can't ship a download")

# Composition — create a new class, nobody affected
class DigitalDelivery:
    def deliver(self, order):
        # generate download link, email customer
        pass

ground_shipper = GroundShipper()
digital_delivery = DigitalDelivery()
ground_shipper.ship(order)
digital_delivery.deliver(order)
```

#### Getting abstraction back with interfaces

Without a parent class, use **interfaces** — lightweight contracts with no implementation baggage. This is the foundation of **dependency injection**.

```python
class DeliveryMethod(ABC):
    @abstractmethod
    def deliver(self, order): pass

class GroundShipper(DeliveryMethod): ...
class DigitalDelivery(DeliveryMethod): ...
```

#### When inheritance still makes sense

- Framework expectations (extending `Activity` in Android)
- Custom exceptions
- Highly repetitive boilerplate where children override one small thing

If you use inheritance, design the parent to be inherited. Keep fields private or final. Create a clean, explicit API for what's meant to be overridden.

**Bottom line**: When in doubt, compose. 90% of the time, prefer composition over inheritance. If you need inheritance-like behavior, use interfaces instead.

### SOLID Principles

#### Single Responsibility Principle (SRP)

> A module should be responsible for one, and only one, **actor**.

The classic phrasing ("one reason to change") can be confusing — fixing bugs and refactoring are also reasons to change. The real intent is about **people**. Software changes to accommodate the changing requirements of the people (actors) who use it.

**Violation**: A `Warehouse` class with:
- `calculate_total_assets` — used by **finances**
- `need_additional_stock?` — used by **warehouse management**
- `save_inventory_records` — used by **engineering**

A change to `get_tabulated_inventory_info` for finances can silently break `need_additional_stock?` for warehouse management.

**Fix**: Split into `AssetCalculator`, `StockManager`, and `InventoryRepository`. Use a Facade to delegate.

**Common concerns**:
- *Duplication* — identical code serving different actors is conceptually different and will evolve separately.
- *Tiny classes* — rarely happens. Even simple operations need several supporting private methods.

**Not to be confused with**: "Functions should do one thing" — that's about function-level cohesion. SRP operates at the module/actor level.

#### Open/Closed Principle (OCP)

> Software entities should be **open for extension but closed for modification**.

Coined by Bertrand Meyer (1988). **Open** = available for extension. **Closed** = available for use via a stable interface. We want both: flexibility without side effects.

**Naive violation**: Adding `store_in_textfile`, `store_in_network`, `store_in_redis` directly to a `Report` class.

**Worse violation**: Subclassing `Report` by storage type. When a second axis appears (language), you get class explosion — `ReportDbEnglish`, `ReportTextfileEnglish`, etc. Storage × Language = N×M classes.

**Fix (Strategy pattern)**: Extract storage behavior behind a `ReportSaver` interface. Inject it into `Report`. New storage = new subclass of `ReportSaver`. No existing code changes.

**Key insight**: It's impossible to make a completely closed program. You choose *what* to close based on what's likely to change. Most design patterns are ways of achieving OCP.

#### Liskov Substitution Principle (LSP)

> Let Φ(x) be a property provable about objects x of type T. Then Φ(y) should be true for objects y of type S where S is a subtype of T. — Barbara Liskov, 1987

**Simplified**: Code that depends on type P should work correctly with subtype C of P.

**LSP is about semantics, not just interfaces**. Implementing the same public interface isn't enough — behavior must also be consistent.

**Classic violation (Square-Rectangle)**: `Square` extends `Rectangle`. Setting `width=4`, `height=5` on a `Rectangle` yields area 20. The same calls on a `Square` (which keeps sides equal) yield area 16. "A square is a rectangle" works in English, not in code.

**Wrong fix**: Type-checking with `if is_a?(Square)` — this spirals as new subtypes appear.

**Right fix**: Don't model `Square` as a subtype of `Rectangle`. Design to interface contracts, not real-world analogies.

**Applies beyond class hierarchies**: Duck typing, REST interfaces, microservice contracts.

**Practitioner insight**: LSP is the most critical for correctness. Fail here and your codebase becomes untrustable. LSP is what lets you swap implementations with confidence. You can't truly achieve LSP without DIP.

#### Interface Segregation Principle (ISP)

> Clients should not be forced to depend on functionality they don't use.

**Violation (big class)**: `BigClass` with lots of functionality — three clients each use only a fraction, but all implicitly depend on everything.

**Fix**: Create 3 smaller interfaces, each covering only the behavior used by one client.

**Violation (inheritance abuse)**: An `AlarmRobot` needs to register with `EmergencyNotifier` (which accepts `Alarm`). Solution? Make `Robot` inherit from `Alarm`. Now every robot client depends on alarm behavior it doesn't need.

**Fix**: Extract an `Alarm` interface. `AlarmRobot` implements both `Robot` and `Alarm`.

**Key nuance**: Sometimes a big class can't be split. ISP urges you to at least protect clients with focused interfaces that expose only the relevant slice of behavior.

#### Dependency Inversion Principle (DIP)

> High-level modules should not depend on low-level modules. Both should depend on abstractions.

"Depend on things that change less often than you do." Abstractions are more stable than concrete classes.

**Violation**: A `Robot` class instantiating `Antenna` inside its constructor — knows too much: class name, constructor args, method name, signature. Any change to `Antenna` forces `Robot` to change.

**Fix — Dependency Injection**:
1. Create a `MessageSender` interface
2. Have `Robot` depend on `MessageSender` (the abstraction)
3. Inject via constructor (or setter)

```java
public class Robot {
    private MessageSender messageSender;
    public Robot(String model, String serial, MessageSender messageSender) {
        this.messageSender = messageSender;
    }
}
```

Now `Robot` doesn't care how messages are sent — antenna, wire, radio. Any `MessageSender` implementation works.

**In dynamically typed languages**: Rely on duck typing. `Robot` needs an object responding to `send_information`. Document the contract with tests.

**On DI frameworks**: Frameworks (Spring, Guice) are useful for large projects, but DI itself is simple. Pass dependencies in the constructor. No framework required.

**Reality check**: You still depend on stable concretions like `String` and `Array`. DIP protects against *unstable* classes.

#### Practitioner insights on SOLID

- **SRP is the most universal** — protects code from changes from different actors. The one to always keep in mind.
- **LSP is most critical for correctness** — fail here and your codebase becomes untrustable.
- **LSP and DIP are interdependent** — you can't fully achieve LSP without DIP.
- **OCP is the least obtainable** — a pipe-dream if applied everywhere. Most design patterns are ways of achieving OCP in specific spots.
- **SOLID is OOP-focused** — applies less in module-based or functional paradigms. Adapt to your language.
- **Logging is the exception** — everyone ignores SOLID for logging. Global loggers are pragmatic.

### Law of Demeter

Don't talk to strangers. A method of an object may only call methods of:
- The object itself
- An argument of the method
- Any object created within the method
- Any direct properties/fields of the object

**Bad**: `customer.order.items[0].price()`
**Good**: `customer.getOrderTotal()`

Chained calls couple your code to the internal structure of multiple objects.

### Encapsulate What Changes

Identify the aspects of your code most likely to change and isolate them behind stable interfaces.

- When change comes, modifications stay local.
- This is the principle behind strategies, factories, and adapters.
- If shipping logic changes often, hide it behind a `DeliveryMethod` interface.

### Hide Implementation Details

A software module provides an interface and does not leak unnecessary information.

- Minimize accessibility of classes and members.
- Don't expose member data in public.
- Avoid putting private implementation details into a class's interface.
- Decrease coupling by hiding more implementation details.

### Curly's Law

**Do One Thing.** Every bit of code should have a single, clearly defined purpose.

### Command Query Separation

Coined by Bertrand Meyer. Each method should be either:
- A **command** (mutates state, returns nothing)
- A **query** (returns data, no side effects)

Never both. Asking a question should not modify the answer. Queries can be used anywhere in any order with confidence; commands require more care.

**Exception**: Popping a stack is a query that modifies state. Useful idioms sometimes break the rule.

### Orthogonality

Things not conceptually related should not be related in the system. The more orthogonal the design, the fewer exceptions — easier to learn, read, and write. Key parameters: symmetry and consistency.

### Robustness Principle (Postel's Law)

> Be conservative in what you send, be liberal in what you accept.

- Code sending data should conform strictly to specifications.
- Code receiving data should tolerate non-conformant input as long as the meaning is clear.
- Ensures providers can evolve while minimizing breakage for existing clients.

### Inversion of Control (Hollywood Principle)

> Don't call us, we'll call you.

Custom code receives the flow of control from a generic framework. Reusable code and problem-specific code are developed independently yet operate together.

**Achieved via**: Factory pattern, Service Locator, Dependency Injection, Template Method, Strategy pattern.

### Tell, Don't Ask

Tell an object what to do; don't ask for its data and make decisions for it.

**Bad**: `if person.age >= 18: person.set_can_drink(True)`
**Good**: `person.check_age()`

---

## Part 3: Design Patterns

Design patterns are repeatable solutions to common software engineering problems. Catalogued by the Gang of Four (1994) into 3 categories:

### Creational — flexible object creation

| Pattern | What it does | When to use |
|---|---|---|
| **Singleton** | Ensures exactly one instance. Like a single DB connection. | Exactly one needed, but often a code smell — creates global state. Consider a static class instead. |
| **Builder** | Constructs complex objects step by step. Like a pizza shop where customers build their own. | Object construction has many steps, optional parameters, or complex configuration. |
| **Factory** | Defines an interface for creating objects; subclasses decide which to instantiate. Like a menu of pre-defined pizzas. | You don't know the exact type needed until runtime. |

### Structural — how objects relate to each other

| Pattern | What it does | When to use |
|---|---|---|
| **Facade** | Provides a simplified interface to a complex subsystem. Like Death Star instructions — thousands of pieces, broken into manageable steps. | You want to hide a messy subsystem behind a clean API. |
| **Adapter** | Makes incompatible interfaces work together. Like a power plug adapter. | You need existing code to work with an interface it wasn't designed for. |

### Behavioral — communication between objects

| Pattern | What it does | When to use |
|---|---|---|
| **Strategy** | Defines interchangeable algorithms; the algorithm varies independently from the caller. Like switching between Google Maps, AllTrails, and Transit. Foundation of dependency injection. | Multiple ways of doing the same thing, want to swap at runtime. |
| **Observer** | One-to-many dependency: when one object changes, all dependents are notified. Like YouTube subscriptions. | Objects need to react to events without tight coupling. Avoids wasteful polling. |

**Key insight**: Design patterns are a shared vocabulary for communicating intent, not a checklist. Knowing them helps you recognize solutions faster, but applying them blindly makes every problem look like a nail. Most patterns naturally emerge from following SOLID + KISS + Separation of Concerns.

---

## Part 4: Infrastructure Principles

### Git: Version Control

Git is a **distributed version control system** — full snapshots at every point in time, every developer has the complete history.

#### The mental model

Other systems track diffs; Git takes a **full photograph** of every file at every commit. Unchanged files link to the previous version — no duplication, maximum efficiency.

#### The three zones

| Zone | Purpose |
|---|---|
| **Working directory** | Where you write code |
| **Staging area** | Preparation zone — what goes in the next snapshot |
| **Repository** | Where commits live permanently |

The loop: **edit → stage → commit**.

#### Core commands (cover 80% of daily work)

| Command | Purpose |
|---|---|
| `git init` | Create a `.git` folder — the Big Bang of a project |
| `git status` | Check what's changed, staged, and which branch |
| `git add .` | Stage all changes for the next snapshot |
| `git commit -m "msg"` | Lock in the snapshot |
| `git log --oneline` | View commit history |

#### Branches — parallel universes

- `git branch <name>` — create
- `git switch <name>` — jump to it
- `git merge <name>` — weave back in
- `git branch -d <name>` — delete after merge

**Merge conflicts**: Git asks "which version?" Pick the version you want, delete the markers, then `git add` and `git commit`.

#### Git ≠ GitHub

Git is the engine. GitHub/GitLab/Bitbucket are garages that host repos in the cloud.

| Command | Purpose |
|---|---|
| `git remote add origin <url>` | Link local repo to remote |
| `git push` | Send commits up |
| `git pull` | Bring changes down (pull before you start, push when you're done) |
| `git clone <url>` | Download full repo with history |

#### Undoing

| Command | Use case |
|---|---|
| `git restore <file>` | Uncommitted mess — resets file to last commit (permanent for uncommitted work) |
| `git revert <commit>` | Safe undo — adds correction commit (doesn't rewrite history) |
| `git reset --hard <commit>` | Nuclear — erases everything after that commit (only on unpushed commits) |
| `git stash` / `git stash pop` | Shelf work mid-feature, bring it back |

#### Professional workflow

1. `git pull` — start fresh
2. `git switch -c feature/thing` — branch per task
3. Write code
4. `git add` + `git commit` — small, frequent commits
5. `git push origin feature/thing`
6. Open a **pull request** — request review
7. Team reviews and approves
8. Merge into `main`
9. Delete the branch

**Main is sacred**: always working, always deployable. Never commit directly to it.

**Extras**: `git diff` (see changes before commit), `git log --graph --oneline` (visual history), `git blame` (who wrote each line), `.gitignore` (files Git should never touch).

### API Authentication

#### Authentication ≠ Authorization

- **Authentication** (who are you?) — the bouncer at the door.
- **Authorization** (what can you do?) — the VIP list.

HTTP is stateless — every request is a blank slate. Authentication solves this amnesia problem.

#### Basic Auth

`username:password` → base64 encode → `Authorization` header.

**Critical**: Base64 is encoding, not encryption. Reversible by anyone. Without HTTPS it's a postcard. With HTTPS it's inside an armored tunnel.

Use for: internal tools, server-to-server, CI/CD, quick prototypes. Never for public-facing apps.

#### Bearer Tokens (Opaque)

Like a festival wristband: log in once, get a random token, send it with every request (`Authorization: Bearer <token>`).

**Pros**: Credentials not sent every request. Easy to revoke (delete from DB).
**Cons**: Every request needs a database lookup. Needs shared storage across servers — doesn't scale horizontally without infrastructure.

#### JWT (JSON Web Tokens)

A passport, not a coat check stub. Three parts separated by dots:

| Part | Content |
|---|---|
| **Header** | Algorithm (`HS256`, `RS256`) and type (`JWT`) |
| **Payload** | Claims — `sub`, `iat`, `exp`, plus custom data (role, permissions) |
| **Signature** | Cryptographic verification — a wax seal that detects tampering |

**Killer advantage**: No database lookup. Pure computation. Works across multiple servers with no shared state.

**Critical trade-off**: Revocation is impossible until expiration. The server never stored the token. Compromised token = valid until expired.

**Mitigation**: Short-lived access tokens (15 min) + long-lived opaque refresh tokens (7 days, stored in DB, revocable).

#### 5 non-negotiable security rules

1. **Always HTTPS**. Everything else is irrelevant without it.
2. **HTTP-only cookies** for storage. Not LocalStorage (XSS reads it). Add `SameSite=Strict` to block CSRF.
3. **Short expiration**. 15 minutes for access tokens. Smaller window = smaller risk.
4. **Never roll your own crypto**. Use battle-tested libraries (jsonwebtoken, PyJWT, etc.).
5. **Pin your algorithm**. Never let the client choose — attackers set `alg: none` and bypass verification.

#### Which one to use

| Scenario | Choice |
|---|---|
| Internal tool, small team | Basic Auth over HTTPS |
| Public API, multiple servers | JWT — stateless, fast, scales horizontally |
| Simple web app, single server | Opaque bearer tokens + sessions — easy revocation |

**Golden rule**: Match complexity to your actual requirements, not the latest trend.

---

## Part 5: Testing Principles

### FIRST

Tests should be:
- **F**ast — you'll run them often
- **I**solated — don't depend on each other or external state
- **R**epeatable — same result every time, anywhere
- **S**elf-validating — pass/fail output, no manual inspection
- **T**imely — written before or alongside production code

### Arrange, Act, Assert (3A)

Structure every test in three parts:
1. **Arrange** — set up preconditions and inputs
2. **Act** — execute the method under test
3. **Assert** — verify the expected result

### Practitioner insights on testing

- **Tests acrete** — don't drop everything to boost coverage. Write tests as you discover bugs or create features. Over time you'll have a useful suite.
- **Make it easy to test** — friction kills test adoption. Invest in developer experience for testing.
- **At least write one test** — a single test per component creates a pattern others will follow.
- **Testable > tested** — testable code is also more extensible and easier to understand. But writing testable code requires writing tests.
- **Tests are documentation** — unit tests (and Storybooks) should show how to use a component without diving into implementation.

---

## Part 6: Practitioner Insights

### On change and design

- **Make non-breaking changes** — instead of breaking callers, keep the old API, mark it deprecated, add the new one. Clean up dead code later.
- **Good code is easy to delete** — well-designed modules can be replaced straightforwardly. Bad code is hard to delete because too many things depend on it implicitly.
- **WET (Write Everything Twice)** — see DRY: Rule of Three.
- **Each block at the same level of abstraction** — don't mix `isEmpty(post)` with `post.body === ''` in the same function.
- **Don't store what you can derive** — compute derived state from source data instead of duplicating it.
- **Collocation** — keep related code (component, tests, styles) close together.
- **Make it work, then make it good, then make it fast** — in that order, and only if needed.
- **Don't let perfect be the enemy of good** — pragmatic progress beats theoretical perfection.
- **Simplicity and readability above all** — if you don't understand your own code tomorrow, that's the biggest code smell.

### On team and process

- **Future developers copy what they see** — you set the pattern. If you write a hack, add a big comment explaining why.
- **Understand the problem before making changes** — the most common source of unmaintainable garbage is not understanding what you're solving.
- **Abstractions are dangerous** — they're design cornerstones. Implement them deliberately, not incidentally.
- **No magic numbers** — name your constants. `DAYS_IN_WEEK` not `7`.
- **Be pragmatic** — every principle has trade-offs. Sometimes the right call is to violate a principle.

---

## Appendix: Connascence (Advanced Coupling Metric)

Connascence is a software quality metric and taxonomy for different types of coupling. Two components are *connascent* if changing one requires changing the other. Lower connascence = higher code quality.

Three properties to evaluate each instance:
- **Strength** — how hard it is to discover or refactor
- **Degree** — how many other entities are connascent
- **Locality** — closer together is better than far apart

### Types ranked by strength (worst → best)

| Type | Example | Description |
|---|---|---|
| **Identity** | Two components must reference the same object instance | Strongest |
| **Value** | Shared constant values must match | ↑ |
| **Timing** | Order of execution must be preserved | ↑ |
| **Execution** | One relies on side effects of another | ↑ |
| **Type** | Type definitions must match across components | ↑ |
| **Meaning** | Specific values carry implicit meaning (e.g., `1` = admin) | ↑ |
| **Algorithm** | Multiple components implement the same algorithm | ↑ |
| **Position** | Argument order in method calls | ↑ |
| **Name** | Method or class names must be consistent | Weakest |

**Goal**: Prefer weaker forms (Name over Identity). Reduce degree and locality of all connascence. Connascence gives developers a precise vocabulary to discuss coupling trade-offs during code review.
