```js
/**
 * Get data from a single column
 * @param {array} dataset - Array containing dataset
 * @param {array} columns - Array containing the names of the columns you want
 * @return {array} array containing values from the selected column
 */

const getColumn = (dataset, column) => {
  return dataset.map((result) => result[column]);
};
```
Function to get the value one certain column of a dataset, that returns the value of the dataset column.


```js
/**
 * Get data from multiple columns
 * @param {array} dataset - Array containing dataset
 * @param {array} columns - Array containing the names of the columns you want
 * @return {array} array containing values from the selected column
 */

const getColumns = (dataset, columns) => {
  return dataset.map((value) => {
    const data = {};

    for (let i = 0; i < columns.length; i++) {
      data[columns[i]] = value[columns[i]];
    }

    return data;
  });
};
```
Function to get the values of multiple columns of a dataset, that returns the specified values of the dataset columns.

```js
/**
 * Get data from multiple columns
 * @param {array} dataset - Array containing dataset
 * @return {array} array containing values from the location column
 */

// location -> latitude & longitude
const getCoords = (dataset) => {
  return dataset.map((el) => {
    return [el.areaid, el.location.latitude, el.location.longitude];
  } );
};
```

Function to get the latitude and longitude from a specific dataset and it returns the areaid, latitude & longitude