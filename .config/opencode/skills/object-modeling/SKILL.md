---
name: object-modeling
description: Decides where behavior and state belong when designing or reviewing modules, classes, and functions. Load when choosing between class or static functions and instance methods, deciding whether a constructor should take a value, or noticing the same argument bundle passed to several methods.
---

# Object Modeling

The `software-design` rule defines module depth and the Red Flags. This skill
supplies the decisions that rule leaves open: where a method belongs, and what
an object's interface should accept.

## When This Applies

- Choosing whether a method belongs on a class or struct, on an instance, or in
  a module or package
- Deciding whether a value should be a constructor argument or a method argument
- Seeing the same group of arguments passed to several methods
- Reviewing a class or module that exposes only class methods or static
  functions

## Judgment Order

Apply these in order and stop at the first that fits.

1. **No receiver and no state** — a pure transformation of its arguments needs
   no object. A module function, a package function, or a static function is the
   right shape.
2. **Touches one object's data** — the method belongs to that object.
3. **The same argument bundle appears in several places** — the bundle is a
   concept without a name. Introduce a named object for it.
4. **A value stays constant for the object's lifetime** — accept it in the
   constructor.
5. **A value varies per call** — pass it as a method argument.
6. **None of the above** — state the responsibility in one sentence. If you
   cannot, the boundary is not decided yet.

## Principles

### Behavior Belongs to the Owner of the Data

A method's home is determined by whose data it touches, not by which declaration
keyword is available. A procedure that reads and writes another object's fields
from outside is feature envy: the owner is missing a method.

```ruby
# The rule lives outside the object that owns the data.
class UserService
  def self.deactivate(user)
    user.status = :inactive
    user.deactivated_at = Time.now
  end
end

# The owner holds the rule, and callers state intent.
class User
  def deactivate
    @status = :inactive
    @deactivated_at = Time.now
  end
end
```

### State Is Decided by Lifetime

A value becomes state only when it stays the same for the object's whole life.
A value that changes per call stays a method argument. Mixing the two produces
temporal coupling: methods start depending on which calls ran before them.

```ruby
# Rebuilding the object to change a per-call flag.
report = Report.new(rows, title, html_only: true)
report.render

# Lifetime-long values become state; per-call values stay arguments.
report = Report.new(rows, title)
report.render(html_only: true)
```

### A Shared Argument Bundle Is a Missing Concept

When several methods take the same group of arguments, callers must know which
values form a unit. That knowledge belongs in a name.

```ruby
# Every caller repeats the same bundle.
Report.generate(rows, title, timezone, locale)
Report.validate(rows, title, timezone, locale)

# The bundle becomes a concept.
ReportInput = Data.define(:rows, :title, :timezone, :locale)

input = ReportInput.new(rows: rows, title: title, timezone: tz, locale: locale)
Report.generate(input)
Report.validate(input)
```

### A Smell Is a Hypothesis, Not a Diagnosis

A class or module that exposes only class methods is not automatically a failed
abstraction. A namespace of stateless functions (`Base64`, `Digest`,
`FileUtils`) hides a large implementation behind a small interface and is a
good abstraction. Look instead for two more reliable signals:

- A domain entity holding no behavior while a `XxxService` holds all of it
  (anemic domain model).
- A name that cannot state its responsibility: `Manager`, `Helper`, `Utils`,
  `Processor`.

### Performance and Design Are Separate Rationales

Avoiding allocation is a legitimate reason to prefer a function or a static
method in a hot loop. It is not a reason to describe that choice as
encapsulation. Allocation cost is usually negligible outside hot paths; if you
believe it matters, measure it rather than assume it.

## Language Notes

- **Ruby** — `def self.x` for a class-level method, `module_function` for a
  namespace. Use a `module` when no instances are ever created; a class-level
  instance variable is effectively a global.
- **Python** — module functions for pure helpers, `@staticmethod` when the
  function is only grouped with the class, `@classmethod` when the class itself
  is the receiver.
- **TypeScript / JavaScript** — module-level functions for pure helpers;
  `static` methods only when the class is genuinely a namespace; a private
  field and a method when the logic needs the instance's state.
- **Go** — there are no classes. A package function that mostly manipulates a
  single type belongs as a method on that type.
- **Rust** — an associated function to construct or namespace; a `self` method
  when the logic needs the value.

## Do Not Apply This Mechanically

These are heuristics. Turning every class method into an instance method, or
every parameter list into an object, trades one shallow design for another and
adds ceremony. Before changing code, confirm the smell with a second signal:
the method reaches into another object's data, you can name the bundle you keep
passing, or the value genuinely outlives the call.

## Related References

Resolve every path below through `Reference Locations` in the core rules.

`~/.config/opencode/references/software-design.md` defines module depth and the
Red Flags these heuristics protect against.
