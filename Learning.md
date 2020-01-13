# React JS

## Application 

IF you have large application , we should have **poped up all the state in the higher order component** and make it stateful component with states.

If you want to **call API** - 

`componentDidMount() {`
    `fetch("http://localhost:3000/stocks")`
      `.then(res => {`
        `return res.json();`
      `})`
      `.then(data => {`
        `this.setState({ stocks: data, displayStocks: data });`
      `});`
  `}`

If you want to **declare a state - initilise a state**
`constructor(props) {`
    `super(props);`
    `this.state = {`
      `stocks: [],`
      `displayStocks: [],`
      `portfolioStocks: []`
    `};`
  `}`

If you want to render **items in child component** then -  pass then as a props to child component and in child component accept it as a props - 

Parent component - 
`<StockContainer`
              `stocks={this.state.displayStocks}`
`/>`

Child component -

`<div>`
`{this.props.stocks}`
`</div>`

If you want to handle click or any changes happens **when child component changes parent **
**want to change parent from child **- 
1. declare a function in parent component -
`     addPortfolio = stock => {`
    `this.setState({`
      `portfolioStocks: [...this.state.portfolioStocks, stock]`
    `});`
  `};`

2. pass the function as a callback to child component 
`            <StockContainer`
              `addPortfolio={this.addPortfolio}`
            `/>`
3. In the child compenent recieve as a prop :  attach the callback to eventHandler i.e - onClick
`   <div`
      `className="card"`
      `onClick={() =>`
        `props.addPortfolio(props.stock)`
      `}`
    `>`
Now with this our callback is bind to eventHandler and when any event occurs in child component, it will populate event to parent component with the help of this binding , we will update the parent component .

If you want to change / update / communicate b/w the sibling- 
1. You need to change the state of parent from one sibbling so that once state is changed in parent , it will re-render the second sibbling because state has changed - 
   second sibbling - 
`           <PortfolioContainer`
              `stocks={this.state.portfolioStocks}`
            `/>`
   In this example -> parent component mainComponent- 
                      We have declared addPortfolio function to add item on Portfolio when stockContainer (one sibling component) is been clicked (we have attached a event handler to sibling to it will change the state in parent thrw callback ) once the state is change , PortfolioContainer will be updated when state is changed from parent which is passed as a prop.

