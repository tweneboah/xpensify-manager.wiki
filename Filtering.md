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

3. At this point the store comprises of expenses and the filters data
 
