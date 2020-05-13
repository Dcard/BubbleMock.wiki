This chapter would show you how to use Bubble to control mock response

## Bubble Interface

* Just select a `Scenario`, then you can enable mock api response.
* You can select **multiple** scenarios.
* If you have many mock responses to **same api endpoint**, it would return the very first mock response on the list.
* If you select **nothing** on the list, than it would call the real api endpoint.

<img src="https://github.com/Dcard/BubbleMock/blob/master/github_image/demo.gif" width="240">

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