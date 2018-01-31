
1、 数字格式化问题，1234567890 --> 1,234,567,890
非正则实现：
let test = '1234567890'

function formatCash(str) {
  let arr = []

  for (let i = 1; i < str.length; i++) {
    if (str.length % 3 && i == 1)
      arr.push(str.substr(0, str.length % 3))

    if (i % 3 === 0)
      arr.push(str.substr(i - 2, 3))

  }

  return arr.join(',')
}

console.log(formatCash(test)) // 1,234,567,890

用正则实现：
let test='1234567890'
let format = test.replace(/\B(?=(\d{3})+(?!\d))/g,',')
      console.log(format)
  练习：1234567890 --> 123***
let test='1234567890'
let format = test.replace(/(\b\w{3})\w+/,'$1***')  
 console.log(format)
