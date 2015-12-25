
It is possible to manipulate the persistence context while in transaction.
Entity states can be merged using the `merge()` method, which updates the state
of the managed entity of the same type and primary key to the state of the
provided entity:

```javascript
entityManager.runTransaction(() => {
  // do some stuff
  
  let managedEntity = entityManager.merge(someDetachedEntity)
})
```

The `merge()` method creates a new, managed, copy of the provided entity if an
entity that matches the provided one is not present in the persistence context.

To detach a managed entity from the persistence context, use the `detach()`
method:

```javascript
entityManager.runTransaction(() => {
  // do some stuff
  
  entityManager.detach(managedEntity)
})
```

Finally, to completely clear the persistence context (this happens
automatically every time a transaction ends) use the `clear()` method:

```javascript
entityManager.runTransaction(() => {
  // do some stuff
  
  entityManager.clear()
})
```
