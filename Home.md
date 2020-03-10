# OkSimple 简单易用，扩展性强的网络请求框架

## Oksimple是什么？
oksimple是一个对okhttp进行二次封装的网络请求库，简单易用，扩展性强，基于okhttp4.X版本和kotlin。

## 为什么使用Oksimple？
想要在Android里进行网络请求，方法很多。底层的诸如volly，httpclient，HttpURLConnection，okhttp。前两个已经过时，而android4.4之后，HttpURLConnection的底层实现通过HttpsHandler转为了okhttp。在这之后，retrofit+okhttp成为了主流。