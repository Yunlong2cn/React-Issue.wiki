父组件到子组件的传值，比较简单，使用 props 即可完成传值过程，如下

父组件中
```
export default class Parent extends Component {
	render() {
		return <Children title="Hello world"/>
	}
}
```

子组件中，可使用 this.props.title 来取得 Hello world
```
export default class Children extends Component {
	render() {
		return <div>{this.props.title}</div>
	}
}
```