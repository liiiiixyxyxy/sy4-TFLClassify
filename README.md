# TensorFlow Lite 图像识别实验

本实验将在 Android 设备上使用 TensorFlow Lite 运行图像识别模型。

## 实验目标

- 使用 TensorFlow Lite Model Maker 训练自定义的图像分类器
- 利用 Android Studio 导入训练后的模型，并结合 CameraX 使用
- 利用手机 GPU 加速模型运行

## 预备工作

1. **安装 Android Studio 4.1 以上版本**
2. **下载初始代码**
   ```bash
   git clone https://github.com/hoitab/TFLClassify.git
   ```
  <img width="1290" height="212" alt="image" src="https://github.com/user-attachments/assets/6e96ee57-ed3e-4d72-ad13-86dc18aff19f" />


## 项目结构

项目包含两个模块：

| 模块 | 说明 |
|------|------|
| `finish` | 已完成的项目，可作为参考 |
| `start` | 实践模块，需要完成代码补全 |

## 运行初始代码

1. 打开 Android Studio，选择 **"Open an Existing Project"**

2. 选择 `TFLClassify/build.gradle` 生成整个项目

3. 第一次编译项目时，弹出 **"Gradle Sync"**，将下载相应的 Gradle wrapper

4. 手机通过 USB 接口连接开发平台，并设置手机开发者选项允许调试

5. 选择真实物理机（而不是模拟器）运行 `start` 模块
 

6. 允许应用获取手机摄像头的权限，得到下述效果图，界面利用随机数表示虚拟的识别结果
 <img width="1080" height="2400" alt="365a90d11f365c7564e56f7dbe0df179" src="https://github.com/user-attachments/assets/1ede0f44-2841-4d59-b106-343373ce5392" />


## 向应用中添加 TensorFlow Lite

1. 选择 **"start"** 模块

2. 右键 **"start"** 模块，或者选择 **File > New > Other > TensorFlow Lite Model**

3. 选择已经下载的自定义训练模型。本教程模型训练任务以后完成，这里选择 `finish` 模块中 `ml` 文件下的 `FlowerModel.tflite`

4. 点击 **"Finish"** 完成模型导入，系统将自动下载模型的依赖包并将依赖项添加至模块的 `build.gradle` 文件

5. 最终 TensorFlow Lite 模型被成功导入，并生成摘要信息
<img width="1488" height="1164" alt="cb006a8ee3c8bc80873a3371d51ad7d6" src="https://github.com/user-attachments/assets/e6b7bf8b-5539-42db-8ae5-e5c43b6574d1" />


### TODO 1：初始化模型实例

定位 `start` 模块 `MainActivity.kt` 文件的 **TODO 1**，添加初始化训练模型的代码：

```kotlin
private class ImageAnalyzer(ctx: Context, private val listener: RecognitionListener) :
        ImageAnalysis.Analyzer {

    // TODO 1: Add class variable TensorFlow Lite Model
    private val flowerModel = FlowerModel.newInstance(ctx)
    
    ...
}
```

### TODO 2：图像格式转换

在 CameraX 的 `analyze` 方法内部，需要将摄像头的输入 `ImageProxy` 转化为 `Bitmap` 对象，并进一步转化为 `TensorImage` 对象：

```kotlin
override fun analyze(imageProxy: ImageProxy) {
    ...
    // TODO 2: Convert Image to Bitmap then to TensorImage
    val tfImage = TensorImage.fromBitmap(toBitmap(imageProxy))
    ...
}
```

### TODO 3：模型推理 + 结果排序

对图像进行处理并生成结果，主要包含下述操作：
- 按照属性 `score` 对识别结果按照概率从高到低排序
- 列出最高 k 种可能的结果，k 的结果由常量 `MAX_RESULT_DISPLAY` 定义

```kotlin
override fun analyze(imageProxy: ImageProxy) {
    ...
    // TODO 3: Process the image using the trained model, sort and pick out the top results
    val outputs = flowerModel.process(tfImage)
        .probabilityAsCategoryList.apply {
            sortByDescending { it.score } // Sort with highest confidence first
        }.take(MAX_RESULT_DISPLAY) // take the top results
    
    ...
}
```

### TODO 4：封装识别结果

将识别的结果加入数据对象 `Recognition` 中，包含 `label` 和 `score` 两个元素。后续将用于 `RecyclerView` 的数据显示：

```kotlin
override fun analyze(imageProxy: ImageProxy) {
    ...
    // TODO 4: Converting the top probability items into a list of recognitions
    for (output in outputs) {
        items.add(Recognition(output.label, output.score))
    }
    ...
}
```

### 注释占位假数据代码

将原先用于虚拟显示识别结果的代码注释掉或者删除：

```kotlin
// START - Placeholder code at the start of the codelab. Comment this block of code out.
/*
for (i in 0 until MAX_RESULT_DISPLAY){
    items.add(Recognition("Fake label $i", Random.nextFloat()))
}
*/
// END - Placeholder code at the start of the codelab. Comment this block of code out.
```
<img width="2559" height="1527" alt="5892a332ecb253ffbd26466562637f89" src="https://github.com/user-attachments/assets/9b22dd64-536a-411a-8a6a-6f14badea226" />

## 以物理设备重新运行 start 模块

最终运行效果：
<img width="1080" height="2400" alt="0345c157740616213e0a7705c13a7e47" src="https://github.com/user-attachments/assets/11b61c4b-dbb2-464f-a7eb-b9a56aa973b0" />
<img width="1080" height="2400" alt="12d121a33a313de61e632443c1edfeb9" src="https://github.com/user-attachments/assets/4ae414bf-ec62-4132-adba-c1fef132f7c3" />



