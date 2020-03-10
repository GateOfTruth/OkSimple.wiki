## ResultCallBack
在开始介绍get，post等请求前，需要先介绍一下ResultCallBack。在Oksimple中，所有的请求回调结果，都是基于ResultCallBack这个抽象类，这个抽象类定义了一系列的抽象方法，并且继承了BaseProgressListener接口实现上传和下载进度监听。不同的请求，需要回调不同的callback。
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
因为我的下载和上传进度是参照[okhttp的官方sample](https://github.com/square/okhttp/blob/master/samples/guide/src/main/java/okhttp3/recipes/Progress.java)来写的，同时也是为了能接入glide监听图片的加载进度，所以默认的上传和下载的进度回调都是在子线程回调，但我们一般展示进度是在主线程，所以我又新增了两个主线程回调的方法。
目前内置了四个callback，涵盖了常用的大部分需求，这四个callback都继承自ResultCallBack，当然，你也可以根据需求重写
- DataCallBack，用于常get,post，文件上传等，需要获取服务器端返回json的都可以重写这个
- FileResultCallBack，用于文件下载，支持断点续传
- GlideCallBack，接入glide，获取glide加载进度
- BitmapResultCallBack，获取bitmap，支持下载进度，通常情况下用不到，因为一般不会直接下载图片，都是接入第三方框架，作为GlideCallBack的父类

## DataCallBack
DataCallBack继承自ResultCallBack并新增了三个方法
```kotlin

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
```

## GsonCallBack
这里我以gson为例子，重写了datacalllback，那么就会是这样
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
```kotlin
 OkSimple.downloadFile(url,filename,filepath).execute(object :FileResultCallBack(){
            override fun downloadProgressOnMainThread(url: String, total: Long, current: Long) {

            }

            override fun downloadProgress(url: String, total: Long, current: Long) {
                super.downloadProgress(url, total, current)
            }

            override fun failure(call: Call, e: Exception) {

            }

            override fun finish(file: File) {
               
            }

        })
```
通过如上代码，便可完成文件下载。下载完的文件，会在finish()方法里回调，finish是FileResultCallBack继承ResultCallBack后新增的方法，用于获取下载完成的文件。Oksimple默认支持断点续传，假如你的服务器不支持断点续传，也可照常下载。如果你不想断点续传，想重新下载，请在下载前把存在的文件删除。在okhttp的逻辑里，是没有断点续传的概念的，只有通过tag取消一个请求，然后再次请求的概念。oksimple默认给每一个请求一个和url一样的tag，也可以自定义tag，具体可以参考例子里的[文件下载](https://github.com/AllenXiao1994/OkSimple/blob/master/app/src/main/java/com/alen/oksimpleutil/DownloadActivity.kt)。downloadProgressOnMainThread和downloadProgress与之前文件上传的uploadProgressOnMainThread和uploadProgress同理。因为我重写了ResponseBody，所以okhttp默认会在子线程回调downloadProgress，如果你想自己控制主线程子线程的切换，同样可以删掉 super.downloadProgress(url, total, current)这句代码即可。


## GlideCallBack
入口类在[这里](https://github.com/AllenXiao1994/OkSimple/blob/master/app/src/main/java/com/alen/oksimpleutil/GlideTestActivity.kt)。如果你看源代码的话，你会发现GlideCallBack是一个空方法。这是因为Oksimple本质是一个网络请求的框架， 不会考虑引入glide等其他库，所以我只是返回了一个重写了responsebody的okhttpclient。因为实现okhttp接入glide获取图片加载进度的思路其实很简单。
首先你需要引入glide相关的库
```kotlin
 implementation 'com.github.bumptech.glide:glide:4.9.0'
 implementation 'com.github.bumptech.glide:annotations:4.9.0'
 kapt 'com.github.bumptech.glide:compiler:4.9.0'//kotlin 使用kapt
 implementation 'com.github.bumptech.glide:okhttp3-integration:4.9.0'//这是glide对okhttp的支持库，必须要引入
```
之后创建一个类，继承自GlideCallBack，类似这样的
```kotlin
class MyGlideCallBack: GlideCallBack() {
    val urlProgressListener= hashMapOf<String,ImageProgress>()
    companion object{
        val instance=MyGlideCallBack()
    }

    override fun downloadProgress(url: String, total: Long, current: Long) {
        OkSimple.mainHandler.post {
            downloadProgressOnMainThread(url, total, current)
        }
    }

    override fun downloadProgressOnMainThread(url: String, total: Long, current: Long) {
        urlProgressListener[url]?.downloadProgress( total, current)
        if (total==current){
            urlProgressListener.remove(url)
        }
    }
}
```
然后创建glidemodule
```kotlin
@GlideModule
class GlideModule :AppGlideModule() {
    override fun registerComponents(context: Context, glide: Glide, registry: Registry) {
        super.registerComponents(context, glide, registry)
        registry.replace(GlideUrl::class.java,InputStream::class.java,OkHttpUrlLoader.Factory(OkSimple.getGlideClient(MyGlideCallBack.instance)))
    }
}
```
<br>

这里需要注意的是，当你调用 registry.replace(GlideUrl::class.java,InputStream::class.java,OkHttpUrlLoader.Factory(OkSimple.getGlideClient(MyGlideCallBack.instance)))方法的时候，你对okhttpclient进行的诸如readTimeout()或者 protocols()等初始化会在glide通过okhttp进行访问的时候保留下来。因为都是同一个okhttpclient。但header，globeheader和globeparams等不会进行保留。因为glide并没有使用我的request。

<br>
           

之后创建一个自定义viewgroup
```kotlin
class GlideProgressImageView(context: Context, attrs: AttributeSet?, defStyleAttr: Int) :
    FrameLayout(context, attrs, defStyleAttr) {
    constructor(context: Context,attrs: AttributeSet?):this(context,attrs,0)
    constructor(context: Context):this(context,null,0)


    private val baseView:View = LayoutInflater.from(context).inflate(R.layout.view_glide_progress,this,true)
    private val imageView=findViewById<ImageView>(R.id.iv_for_glide)
    private val progress=findViewById<ProgressBar>(R.id.progress_glide)

    fun<T> into(url:String,requestBuilder:RequestBuilder<T>){
        requestBuilder.into(imageView)
        MyGlideCallBack.instance.urlProgressListener[url]=object :ImageProgress{
            override fun downloadProgress(total: Long, current: Long) {
                val totalDouble=total.toDouble()
                var percent=current/totalDouble
                percent*=100
                progress.progress=percent.toInt()

            }

        }
    }

}
```
使用的时候这样使用
```kotlin
class GlideTestActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_glide_test)
        val url="https://images.pexels.com/photos/1837591/pexels-photo-1837591.jpeg?cs=srgb&dl=architecture-big-ben-bird-s-eye-view-1837591.jpg&fm=jpg"
        val url2="https://images.pexels.com/photos/1414050/pexels-photo-1414050.jpeg?cs=srgb&dl=architecture-big-wheel-buoy-1414050.jpg&fm=jpg"
        val options=RequestOptions().diskCacheStrategy(DiskCacheStrategy.NONE)
        glideProgressImageView.into(url,GlideApp.with(this).load(url).apply(options))
        glideProgressImageView2.into(url2,GlideApp.with(this).load(url2).apply(options))

    }
}
```


[view_glide_progress](https://github.com/AllenXiao1994/OkSimple/blob/master/app/src/main/res/layout/view_glide_progress.xml)和[activity_glide_test](https://github.com/AllenXiao1994/OkSimple/blob/master/app/src/main/res/layout/activity_glide_test.xml)请点击查看
。详细的代码都在demo里，我在这里说一下实现glide进度监听的原理。要实现glide进度监听，首先就是要在AppGlideModule里调用Registry.replace，把glide原来使用的httpurlconnection替换为okhttp，在替换的时候，需要传入一个callback统一接收所有url的回调，这里我继承我的GlideCallBack，在回调的时候通过url进行区分。剩下的就很简单了，每次glide 加载前，传入一个url和listener到MyGlideCallBack中，这样，就完成了glide的进度监听。至于具体使用过程中，如何封装，我的demo也仅供参考。
