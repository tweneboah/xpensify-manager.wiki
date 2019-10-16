# Filtering

## STEPS:

* Create two data
 1. Expenses Data
 2. Filters data

### Expenses data
* This is the structure of the expenses data

```js
const expenses = {
       description,
        note,
        createdAt,
        amount, 
        
    }
```

### Filters data Structure

```js
const filtersDefaultState = {
  text: "",
  sortBy: "date", //we will sort either by date or amount
  startDate: undefined,
  endDate: undefined
};
```
## NOTE: 
* These two data are unrelated but the fields in the filters data will be compared to a field in the expenses data for example if want to filter by text, we will compare to the field of description in the expenses field.

* If we want to filter by date, we will compare the createdAt in the expenses data to either by startDate or endDate. This is a little tricky because we will accept the date from the user either the data that they selecting is higher than the date the actual expenses was created or not

* If we want to sort the data in ascending or descending order by amount or by date we will compare the amount and the createdAt value in the expenses to the sortBy which is either by date or by amount in the filter data 

## Next: How can we make these two data talk to each other?

1. We will create a store that will house these two data using combineReducer from redux

```js

const rootReducer = combineReducers({
  expenses: expensesReducer,
  filters: filterReducer
});

```

2. Create a store

```js
const store = createStore(rootReducer);
```

3. At this point, the store comprises of expenses and the filters data

4. Next, we have to filter the store to return a different data other than the original data so we have to create a function that will take our filtering and sorting logic and we will dispatch that function to the store to return our data based  on our filtering

### function to filter and sort the data in the store

```js
const getVisibleExpenses = (expenses, {text, sortBy, startDate, endDate}) => {
    return expenses.filter((expense) => {
      const startDateMatch = typeof startDate !== 'number' || expense.createdAt >= startDate;
      const endDateMatch = typeof endDate !== 'number' || expense.createdAt <= endDate;
      const textMatch = expense.description.toLowerCase().includes(text.toLowerCase());
      return startDateMatch && endDateMatch && textMatch
    }).sort((a, b) => {
      if(sortBy === 'date'){
        return a.createdAt < b.createdAt ? 1: -1;
      }else if(sortBy === 'amount') {
        return a.amount < b.amount ? 1: -1;
      }
      
    });
  };

```

5. To able to display all the expenses we will connect our component to redux store using connect() function and then we will create a high order component called mapStateToProps to pull all the expenses like so;

```js

import React from 'react';
import { connect} from 'react-redux';
import ExpensesListItem from '../ExpensesList/ExpensesListItem'
import getVisisbleExpenses from '../../selectors/expenses-selectors';
import ExpenseListFilters from '../ExpenseListFilters'

const ExpensesList = ({expenses}) => {
    console.log('ExpensesList', expenses)
    return (
        <div>
            <h1>ExpensesList</h1>
            <ExpenseListFilters/>
            <p>Total Expenses : {expenses.length}</p>
            {expenses.map((expense) => (
                <ExpensesListItem key = {expense.id}  expense = {expense}/>
            ))}
        </div>
    );
};

const mapStateToProps = (state) => {
    console.log('MAP', state)
    return {
        expenses: state.expenses
    }
}
export default connect(mapStateToProps) (ExpensesList);
```

6. At this point our getVisisbleExpenses function has not been dispatch to our redux store to gives us data based on our filtering so what we will do is we will import the function and pass the data from mapStateToProps to the function because that functions takes two arguments thus expenses and filters so will pass that data to the getVisisbleExpenses and that functions will return data base on our filtering from the user


```js
import React from 'react';
import { connect} from 'react-redux';
import ExpensesListItem from '../ExpensesList/ExpensesListItem'
import selectedMethod from '../../selectors/expenses-selectors';
import ExpenseListFilters from '../ExpenseListFilters'

const ExpensesList = ({expenses}) => {
    console.log('ExpensesList', expenses)
    return (
        <div>
            <h1>ExpensesList</h1>
            <ExpenseListFilters/>
            <p>Total Expenses : {expenses.length}</p>
            {expenses.map((expense) => (
                <ExpensesListItem key = {expense.id}  expense = {expense}/>
            ))}
        </div>
    );
};

const mapStateToProps = (state) => {
    console.log('MAP', state)
    return {
        expenses: getVisisbleExpenses(state.expenses, state.filters)
    }
}
export default connect(mapStateToProps) (ExpensesList);

```
 
7. Anytime any values from expenses or filters reducers changes our store re-renders to return new data, and that's fantastic!!!!!1
