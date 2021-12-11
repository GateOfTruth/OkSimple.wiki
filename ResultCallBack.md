## ResultCallBack
在Oksimple中，所有的请求回调结果，都是基于ResultCallBack这个抽象类，这个抽象类定义了一系列的抽象方法，并且继承了BaseProgressListener接口实现上传和下载进度监听。不同的请求，需要回调不同的callback。
``` kotlin
abstract class ResultCallBack : BaseProgressListener {
    /**
     * 做文件下载用的
     */
    val urlToBeanMap= hashMapOf<String,DownloadBean>()
    /**
     * 开始网络请求之前调用，在主线程回调，可以用来弹出dialog等
     */
    abstract fun start()

    /**
     * 和okhttp3.Callback.onResponse(call: Call, response: Response) 同步回调，用于获取请求的结果
     */
    abstract fun response(call: Call, response: Response)
	
    /**
     * 和okhttp3.Callback.onFailure(call: Call, e: IOException) 同步回调，用于接受异常，在主线程回调
     */
    abstract fun failure(call: Call, e: Exception)

    /**
     * 当responseBody 为空时回调 
     */
    abstract fun responseBodyGetNull(call: Call, response: Response)

    /**
     * 捕获诸如gson解析抛出的JsonSyntaxException之类的异常
       需要注意的是，下文中的大部分ResultCallBack的子类，otherException的默认实现都是调用failure方便进行错误的统一处理，有特殊需要 
       的话，可以自己进行重写。
     */
    abstract fun otherException(call: Call, response: Response, e: Exception)
    
}
```
而BaseProgressListener则没什么好说的了
```kotlin
interface BaseProgressListener {

    fun downloadProgress(url:String,total: Long, current: Long)

    fun downloadProgressOnMainThread(url:String,total: Long, current: Long)

    fun uploadProgress(fileName: String, total: Long, current: Long)

    fun uploadProgressOnMainThread(fileName: String, total: Long, current: Long)

}
```
下载和上传进度重写了RequestBody和ResponseBody，这样做的好处是可以为接入glide监听图片的加载进度，所以默认的上传和下载的进度回调都是在子线程回调，但我们一般展示进度是在主线程，所以我又新增了两个主线程回调的方法。
目前内置了四个callback，涵盖了常用的大部分需求，这四个callback都继承自ResultCallBack，当然，你也可以根据需求重写
- DataCallBack，通常用于get,post，文件上传等。需要获取服务器端返回json的情况都可以使用这个
- FileResultCallBack，用于文件下载，支持断点续传
- GlideCallBack，接入glide，获取glide加载进度
- BitmapResultCallBack，获取bitmap，支持下载进度，通常情况下用不到，因为一般不会直接下载图片，都是接入第三方框架，作为GlideCallBack的父类

## DataCallBack
DataCallBack继承自ResultCallBack并新增了三个方法，并且在构造方法里可以传入一个布尔值，该布尔值标识最后的结果是否要传递到主线程，**默认是true**。设置该构造函数的原因在于，okhttp的异步请求，本身是会新开一个线程的，某些请求从发出到最后结束，都不需要和主线程或者UI发生交互，比如某些涉及到数据库读写的请求，或者配置读写请求，这个时候你可以传入false，表示该请求从始至终不和主线程发生交互，包括异常捕获，也是在子线程进行异常捕获，包括failure方法最后的回调也会在子线程。**BitmapResultCallBack和FileResultCallBack同理。继承自这三个callback的子类，如果要使用这个功能，需要自行配置构造函数并传递参数。**
```kotlin
abstract class DataCallBack<E>(private val isMainThread: Boolean = true) : ResultCallBack() {
  /**
  *对传入responseBody.string()进行预处理，例如不想实体类太复杂的话，可以在这里使用JSONObject等对服务器返回的json进行成功或者失败判断的预处理
  */
open fun preProcessBodyString(bodyString:String):String

 /**
  * 需自己根据需要进行重写，传入preProcessBodyString()返回的数据，返回泛型参数。
  */
abstract fun stringToData(string:String):E
 
 
 /**
  * 最终返回结果，在主线程回调。
  */
abstract fun getData(data: E, rawBodyString: String, call: Call, response: Response)

}
```

## GsonCallBack
GsonCallBack是我以gson为例子，重写了datacalllback，方便大家理解datacalllback的用法，诸如gson，moshi，fastjson等用来序列化和反序列化的对象，建议做单例处理，这里只是作为演示用。重写datacalllback，主要是重写stringToData方法。重写的意义在于把服务器端返回的json数据，转化为泛型定义的实体类，这里你可以使用gson，fastjson。也可以不像我一样使用getGenericSuperclass方法，而改为直接传入一个class类，都是可以的，看自己的喜好。
```kotlin
abstract class GsonCallBack<E> :DataCallBack<E>() {
    private val gson=Gson()
    override fun stringToData(string: String): E {
        val type=(javaClass.genericSuperclass as ParameterizedType).actualTypeArguments[0]
        return gson.fromJson(string,type)
    }

}
```

## FileResultCallBack
FileResultCallBack通常用做文件下载，它继承自ResultCallBack并新增了finish方法
```kotlin
    abstract fun finish(file:File)
```
finish方法是FileResultCallBack继承ResultCallBack后新增的方法，下载完的文件，会在finish()方法里回调。Oksimple默认支持断点续传，假如你的服务器不支持断点续传，也可照常下载。如果你不想断点续传，想重新下载，请在下载前把存在的文件删除。在okhttp的逻辑里，是没有断点续传的概念的，只有通过tag取消一个请求，然后再次请求的概念。oksimple默认给每一个请求一个和url一样的tag，也可以自定义tag。


## BitmapResultCallBack
BitmapResultCallBack通常用做图片下载，它继承自ResultCallBack并新增了finish方法。通常情况下来说，这个callback用的会比较少。他的子类GlideCallBack会用的比较多。因为需要通过它，来完成对glide进度的监听。3.1.4版本及以后的版本，去除了BitmapResultCallBack对图片的进度下载监听，因为实际情况中，直接通过response的stream读取图片的情况很少
```kotlin
     abstract fun finish(bitmap: Bitmap)
```

## GlideCallBack
GlideCallBack继承自BitmapResultCallBack。用来完成对glide进度的监听。但它是个空方法。使用方法参考[glide图片加载进度监听
](https://github.com/GateOfTruth/OkSimple/wiki/%E7%BD%91%E7%BB%9C%E8%AF%B7%E6%B1%82#glide%E5%9B%BE%E7%89%87%E5%8A%A0%E8%BD%BD%E8%BF%9B%E5%BA%A6%E7%9B%91%E5%90%AC)

### 以上相关的callback就是Oksimple的核心，之后的post，get，文件上传下载进度监听也都是基于这些callback进行操作