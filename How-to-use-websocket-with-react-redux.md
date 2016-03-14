/src/components/websocket/index.js
```
import React, {Component} from 'react'
import {connect} from 'react-redux'
import {createSocket} from './actions'

@connect(state => ({
	socket: state.socket,
	user: JSON.parse(state.user.user),
	isLogin: state.user.isLogin
}), {createSocket})
export default class CWebSocket extends Component {
	static propTypes = {
		url: React.PropTypes.string.isRequired,
		onMessage: React.PropTypes.func.isRequired,
		debug: React.PropTypes.bool
	}

	static defaultPropTypes = {
		debug: false
	}

	constructor(props, context) {
		super(props)
		this.state = {
			ws: new WebSocket(this.props.url) // 创建 ws 链接
		}
	}

	log(text) {
		this.props.debug && console.log(new Date(), text)
	}

	componentWillMount() {
		this.log('WebSocket componentWillMount')
		let that = this
		let ws = that.state.ws
		console.log('ws', ws)

		ws.addEventListener('open', () => {
			that.log('WebSocket connected')
			if(this.props.isLogin == 'true') ws.send(JSON.stringify({
				cmd: 'login',
				uid: this.props.user.uid
			}))
		})

		ws.addEventListener('message', e => {
			that.log(e.data)
			let json = JSON.parse(e.data)
			if(json.cmd == 'login-success') {
				console.log('我连接服务器成功，并且也知道了我自己的身份了', json)
			} else if(json.cmd == 'message' || json.cmd == 'all') {
				that.props.onMessage(JSON.stringify(json.data))
			}
			
		})

		ws.addEventListener('error', e => {
			that.log(e)
		})

		ws.addEventListener('close', () => {
			that.log('WebSocket disconnected')
		})

		this.props.createSocket(ws)
	}
	
	componentWillUnMount() {
		this.log('WebSocket componentWillUnMount')
		this.state.ws.send(JSON.stringify({
			cmd: 'offline'
		}))
		this.state.ws.close()
	}

	render() {
		return <div {...this.props}></div>
	}
}
```

/src/components/websocket/action.jsx
```
export const createSocket = socket => {
	return {
		type : 'NEW_WEBSOCKET',
		socket: socket
	}
}
```

And then use it on the page
```
render(
	<Provider store={store}>
		<div>
			<Router history={hashHistory}>
				<Route path="/" component= { Layout } >
					<IndexRoute component={ Dashboard } />
					<Route path="welcome" component={Welcome}/>
				</Route>
			</Router>
			<DevTools />
			<WebSocket url="ws://localhost:3000" debug={true} />
		</div>
	</Provider>,
	document.getElementById('mount')
);
```