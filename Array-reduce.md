[Array.prototype.reduce()](https://developer.mozilla.org/zh-TW/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce)

將一個累加器及陣列中每項元素（由左至右）傳入回呼函式，將陣列化為單一值。

1 數組裡所有值的和

```js
const arr = [1, 2, 3, 4];
const initVal = 0;
const total = arr.reduce((acc, cur, index, array) => {
  console.log(acc, cur);
  // 0 1
  // 1 2
  // 3 3
  // 6 4
  return acc + cur;
}, initVal);
console.log(total); // 輸出：10
```

2. 將二維數組轉換為一維數組

```js
const res = [1, [2, 3], 4].reduce((acc, cur) => {
  if (typeof cur === "object") {
    acc = acc.concat(cur);
  } else {
    acc.push(cur);
  }
  return acc;
}, []);
console.log(res);
```

`[1, [2, 3], 4].flat(1); // 輸出：[1, 2, 3, 4]`

3 計算數組中每個元素出現的次數

```js
const arr = ['kobe', 'james', 'kobe', 'jim', 'wade', 'wade', 'kobe'];
const res = arr.reduce((acc, cur) => {
    if(cur in acc) {
        acc[cur]++;
    } else {
        acc[cur] = 1;
    }
    return acc
}, {})
console.log(res) // 輸出：{ kobe: 3, james: 1, jim: 1, wade: 2 }
```

4 按屬性對object進行分類

```js
const players = [
        { name: 'kobe', number: 24 },
        { name: 'James', number: 23 },
        { name: 'Jordon', number: 23 },
        { name: 'George', number: 24 }
];
const groupe = players.reduce((acc, item) => {
        if(!(item.number in acc)) {
            acc[item.number] = [];
        }
        acc[item.number].push(item);
        return acc
}, {})
console.log(groupe)
// 輸出
{
    23: [
        { name: 'James', number: 23 },
        { name: 'Jordon', number: 23 },
    ],
    24: [
        { name: 'kobe', number: 24 },
        { name: 'George', number: 24 }
    ]
}
```

5 計算數組中的最大值

```js
const arr = [3, 4, 9, 6, 10, 2];
const max = arr.reduce((pre, cur) => Math.max(pre, cur));
console.log(max) // 輸出：10

// 也可以使用`Math.max`配合擴展運算符找出最大值
Math.max(...arr)  // 輸出：10
```

6 數組去重

```js
const arr = [3, 4, 3, 6, 10, 4, 5];
const newArr = arr.reduce((retArr, cur) => {
    if(retArr.indexOf(cur) === -1) {
        retArr.push(cur);
    }
    return retArr
}, [])
console.log(newArr) // 輸出：[3, 4, 6, 10, 5]

// 也可以使用Set數據結構來實現
[...new Set(arr)]; // 輸出：[3, 4, 6, 10, 5]
```

## 實現

* reduce是個函數，且有一個返回值；
* reduce接受兩個參數，第一個是callback函數，第二個是初始值（可選）；
* callback函數接受4個參數：累加器、當前值、當前索引、原數組；
* callback函數有返回值，且返回值會賦值給第一個參數；

```js
Array.prototype.selfReduce = function (callback, initValue) {
        // 獲取源數組
        const originArray = this;

        // 判斷源數組是否為空，如果為空，拋出異常
        if(!originArray.length) {
            throw new Error('selfReduce of empty array with no initial value');
        }

        // 聲明累計器
        let accumulator

        // 是否有初始值情況
        // 設置累計器初始值（如果有初始值，第一次調用`callback`時，`callback`的第一個參數的值為初始值，否則為源數組的第一項）
        if (initValue === undefined) {
            accumulator = originArray[0];
        } else {
            accumulator = initValue;
        }

        // 遍歷數組，執行`callback`函數
        for (let i = 0; i < originArray.length; i++) {
            // 如果沒有初始值且是最後一次循環，不再執行callback
            if (initValue === undefined && (i + 1) === originArray.length) break;

            // 循環執行 `callback`
            // 這裡判斷一下`currentValue`
            // 因為有初始值時，`currentValue`是`originArray[i]`
            // 沒有初始值時`currentValue`是`originArray[i + 1]`
            accumulator = callback(accumulator, initValue === undefined ? originArray[i + 1] : originArray[i], i, originArray);
        }

        // 把累計器返回出去
        return accumulator
}
```

testing

```js
// 找出最大值
const r = [2, 4, 8, 1].selfReduce((a, b) => Math.max(a, b))
console.log(r) // 輸出： 8
```
