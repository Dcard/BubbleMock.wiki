This chapter would show you how to setup BubbleMock. If you **DO NOT** want to support changing mock response through Bubble in run time, you just have to do these _first three steps_. 

### 1. Import library [![](https://jitpack.io/v/Dcard/BubbleMock.svg)](https://jitpack.io/#Dcard/BubbleMock)

```
implementation 'com.github.Dcard:BubbleMock:0.0.6'
```

### 2. Init `MockBubbleManager` with `MockResource`
- You can init MockBubbleManager in your Application class.
- `MyMockSource`, inherited from `MockSource`, would setup all the mock model.

```
class DcardApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        
        MockBubbleManager.init(MyMockSource())
    
    }
}
```

### 3. Add `BubbleMockInterceptor` into OkHttpClient.Builder

```
val mockInterceptor = BubbleMockInterceptor(
    isEnable = true
)
      

Retrofit.Builder()
    .addConverterFactory(GsonConverterFactory.create(Gson()))
    .baseUrl(BASE_URL)
    .client(
        OkHttpClient.Builder()
            .addInterceptor(mockInterceptor)
            .build()
    )
    .build()
```

> If you don't want to support changing mock response through Bubble in run time, you just have to do these first three steps. 

### 4. Declare `BubbleActivity` in AndroidManifest
- You have to implement your `AppTheme.NoActionBar` style, or just use `AppTheme` is fine as well. 

```
<activity
	android:name="tw.dcard.bubblemock.sample.screen.BubbleActivity"
	android:allowEmbedded="true"
	android:documentLaunchMode="always"
	android:resizeableActivity="true"
	android:theme="@style/AppTheme.NoActionBar"
	tools:ignore="UnusedAttribute" />
```
### 5. Call bubble launcher

```
class YourActivity: AppCompatActivity(){
    override fun onCreate(savedInstanceState: Bundle?) {
    
        MockBubbleManager.getInstance().launchBubble(
            activity = this, 
            isEnable = true
        )
    }
}
```

## Attention
Cause Bubble is a type of Notification, you have to make sure that it's enable. 
You can check the switches below are all turn on.

### Developer options
- In Android 10, Bubble SDK is not public, so you have to enable it in **Developer options**
<img src="https://github.com/Dcard/BubbleMock/blob/master/github_image/Screenshot_20200512-222840.png" width="200">

### App info > Notifications
<img src="https://github.com/Dcard/BubbleMock/blob/master/github_image/Screenshot_20200512-222936.png" width="200">

### App info > Notifications > Mock Bubble
- If you enable `Do Not Disturb` mode, It make sure that you check the option `Override Do Not Disturb` 
<img src="https://github.com/Dcard/BubbleMock/blob/master/github_image/Screenshot_20200512-222944.png" width="200">