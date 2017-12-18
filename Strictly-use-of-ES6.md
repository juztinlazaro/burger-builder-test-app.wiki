```
 // BAD
  return {
    ...state,
    TodoList: TodoList.contact(todo),
  }
  
  // good
  return {
    ...state,
    TodoList: ...todo,
  }
```


```
  // bad
  function todo(tile) {
    return title
  }

  // good
  const todo = title => title
```


``` 
   // bad
  const TodoSuccessMessage = 'api.todo.com/' + todoTitle + '/' + todoDescription

  // good
  const ToodSuccessMessage = `api.todo.com/${todoTitle}/${todoDescription}`