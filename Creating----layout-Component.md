* Creating component

```
  // bad
  import React from 'react';

  class Todo extend React.Component {
    ......
  }

  // good
  import React, { Component } from  'react'
  
  class Todo extends Component {
     .....
  }
```

* Component with shouldComponentUpdate
  - 