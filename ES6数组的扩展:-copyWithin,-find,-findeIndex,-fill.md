// 在当前数组内部，将指定位置的成员复制到其他位置（会覆盖原有成员），然后返回当前数组。也就是说，使用这个方法，会修改当前数组。
// Array.prototype.copyWithin(target, start = 0, end = this.length)
// target（必需）：从该位置开始替换数据。
// start（可选）：从该位置开始读取数据，默认为0。如果为负值，表示倒数。
// end（可选）：到该位置前停止读取数据，默认等于数组长度。如果为负值，表示倒数。

let arr = [1,2,3,4,5,6]
arr.copyWithin(0,arr.length-2, arr.length)
console.log(...arr)
// 5 6 3 4 5 6
// 数组实例的find()和findIndex()
// find方法，用于找出第一个符合条件的数组成员。它的参数是一个回调函数，所有数组成员依次执行该回调函数，直到找出第一个返回值为true的成员，然后返回该成员。如果没有符合条件的成员，则返回undefined。
arr = [1, 2, 3, 8, 10]
arr.find(e => e > 3)
// 8
// findIndex方法的用法与find方法非常类似，返回第一个符合条件的数组成员的位置，如果所有成员都不符合条件，则返回-1。
arr.findIndex(e => e > 3)
// 3
// 数组实例的fill()
// fill方法使用给定值，填充一个数组。
arr = new Array(5).fill(8)
console.log(...arr)
// 8 8 8 8 8

// fill方法用于空数组的初始化非常方便。数组中已有的元素，会被全部抹去。
// fill方法还可以接受第二个和第三个参数，用于指定填充的起始位置和结束位置。
arr.fill(6, 0, 3)
console.log(...arr)
// 6 6 6 8 8