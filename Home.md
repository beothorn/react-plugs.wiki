Welcome to the react-plugs wiki!

# Debugger connection

This will print some debugging:

```javascript
hub.plug({
  name: "Debugger",
  inputs: [{
    source: "Hub:debug",
    inputSubscriber: (a: string) => console.log(a)
  }]
})
```

# Custom renderer

```javascript
new Hub((components, props) => 
  ReactDOM.render( 
    HubComponent({ components, props, sorter: (a: string, b: string) => a.localeCompare(b) }), 
      document.getElementById('main')
  )
)
```


