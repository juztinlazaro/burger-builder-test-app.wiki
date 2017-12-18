In creating action we use redux-actions, for more info here
  ##### https://github.com/reduxactions/redux-actions

Rules: 
 * camelcase
 * if the action is request always put an EPIC in first word
 * type is UPPERCASE

  ```
  /// bad
  export const getTodoList = createAction(Types.GET_TODO_LIST_EPIC)
  
  // good
  export const getTodoListEpic = createAction(TYPES.GET_TODO_LIST_EPIC)
  export const getTodoListSuccess = createAction(TYPES.GET_TODO_LIST_SUCCESS)
  ```