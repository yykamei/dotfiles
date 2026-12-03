# Code Shape

## When this rule applies

When writing or changing production code: a new function, method, hook,
class, or module, or a change to an existing function's signature or control
flow. It does not apply to formatting, local variable names, or test code.

## Rule

Readability is decided when pieces are composed, not when each line is
written. Each line below can be correct on its own while the whole function
is unreadable. Check these before finishing a function.

1. **No boolean parameter that switches behavior.** If `true` and `false`
   run different paths, expose two functions whose names say which path they
   take, or one function taking a named options object.
2. **No predicate callback in a fetch or scan loop.** Return the data and
   let the caller filter, or take a value (an id, a threshold) and name the
   condition inside. A caller must not have to inline a lambda to follow the
   control flow.
3. **One async function awaits one resource.** Two or more `await`s of
   different resources mean the function owns two responsibilities: split it
   and let the caller compose the order.
4. **A name states when the value is true, not how it is set.** `mounted`
   says how a flag is assigned; `isRouteChangePending` says when it holds. A
   reader must be able to judge the name without finding the assignment.
5. **Identifiers owned by another module come from that module.** No string
   prefixes, key formats, or magic values re-derived at the call site.
6. **Workaround knowledge stays with the constraint it compensates for.** If
   a call must be skipped because an endpoint is not idempotent, that
   decision belongs in the API module, not in a caller that also manages
   unrelated state.

When one of these conflicts with the surrounding structure, follow the
surrounding structure and say why. Do not restructure adjacent code as a
side effect of the current change.

## Example

The names below are illustrative; the shapes are the point.

```ts
// Before: three shapes tangled in one function
async function loadUsers(
  teamId: string,
  skipSync: boolean,
  accept: (user: User) => boolean,
) {
  const users = await userApi.list(teamId);
  const accepted = users.filter((user) => !user.disabled && accept(user));
  if (!skipSync) await userApi.sync(teamId);
  return accepted;
}

// After: one resource per function, no switching flag, no callback
async function listEnabledUsers(teamId: string): Promise<User[]> {
  const users = await userApi.list(teamId);
  return users.filter((user) => !user.disabled);
}

async function syncTeam(teamId: string): Promise<void> {
  await userApi.sync(teamId);
}
```

The caller now composes the order, and decides the extra filter itself:

```ts
const assignable = (await listEnabledUsers(teamId)).filter(isAssignable);
if (shouldSync) await syncTeam(teamId);
```
