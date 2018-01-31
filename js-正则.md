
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

2、获取链接 https://www.baidu.com?name=jawil&age=23 name的value值
非正则实现：
function getParamName(attr) {

  let search = 'https://www.baidu.com?name=jawil&age=23' // "?name=jawil&age=23"

  let param_str = search.split('?')[1] // "name=jawil&age=23"

  let param_arr = param_str.split('&') // ["name=jawil", "age=23"]

  let filter_arr = param_arr.filter(ele => { // ["name=jawil"]
    return ele.split('=')[0] === attr
  })

  return decodeURIComponent(filter_arr[0].split('=')[1])
}

console.log(getParamName('name')) // "jawil"

用正则实现：

function getParamName(attr) { 
  let match = RegExp(`[?&]${attr}=([^&]*)`) //分组运算符是为了把结果存到exec函数返回的结果里
    .exec('https://www.baidu.com?name=jawil&age=23') 
  return match && decodeURIComponent(match[1].replace(/\+/g, ' ')) // url中+号表示空格,要替换掉
}
  
console.log(getParamName('name'))  // "jawil"


