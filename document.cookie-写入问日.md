无论写入cookie的封装如何写，最终还是通过

document.cookie = "key=" + encodeURIComponent(value) 写入cookie的

不能使用变量引用的方式 
cookie  = document.cookie
cookie = "key=" + encodeURIComponent(value) 这样不会报错，但是写入不了cookie
