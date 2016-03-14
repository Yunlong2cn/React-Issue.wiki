1、radio 的默认状态，如果使用 defaultChecked 且不进行赋值则默认为 true 即选中状态
```
<input type="radio" defaultChecked={false}/>
```
2、使用 state 默认状态
```
<input type="radio" defaultChecked={this.state.checked}/>
```