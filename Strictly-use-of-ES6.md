Dont use ES5, use ES6 if can

```
 // BAD
  return {
    ...state,
    TodoList: TodoList.concat(todo),
    TodoNames: TodoNames.concat()
  }
  
  // good
  return {
    ...state,
    TodoList: [...TodoList, todo],
    TodoNames: {
       ...todoNames,
       names,
    }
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
```

more info here
  ### https://github.com/lukehoban/es6features
  ### http://es6katas.org/