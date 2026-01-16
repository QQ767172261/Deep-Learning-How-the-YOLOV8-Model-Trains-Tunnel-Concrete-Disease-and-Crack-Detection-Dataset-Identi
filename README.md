**
隧道混凝土病害及裂缝检测数据集 通过训练的权重推理识别检测渗漏、裂缝、剥落 隧道场景下的病害识别
## 1031张 隧道裂缝检测数据集 voc格式 3类 渗漏、裂缝、剥落

**
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/a7f0c7c5f43446cdb40e5426bc40a82f.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/090f7c4270e048e0b0291fa25f1d3eef.png)

1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/c81b74f2035e487eaeaf70b458823452.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/d9a5be673b494b7c8570a2e7f8d47294.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/eb86c52ba99b414098cb4f4a2f1b488a.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/1b5c2023e2a74bf59a81e8ace0f147dc.png)


---

### 📊 数据集总体信息表

| 项目 | 内容 |
|------|------|
| 数据集名称 | 隧道缺陷检测数据集（VOC格式） |
| 图像总数 | 1,031 张 |
| 标注格式 | PASCAL VOC 格式（XML 文件） |
| 目标类别数 | 3 类 |
| 缺陷类型 | 渗漏、裂缝、剥落 |
| 标注工具 | 通常使用 LabelImg 等工具标注 |
| 适用任务 | 目标检测（Object Detection） |
| 可转换格式 | 支持转为 YOLO、COCO 等格式用于不同模型训练 |

---

### 🏷️ 类别定义与统计表（建议）

| ID | 中文名称 | 英文名称 | 说明 | 示例特征 |
|----|----------|----------|------|-----------|
| 0 | 渗漏 | Water Leakage / Seepage | 隧道壁面出现水迹、滴水或潮湿区域 | 多呈条状、斑块状，颜色偏暗或反光 |
| 1 | 裂缝 | Crack | 混凝土表面开裂，包括横向、纵向和网状裂纹 | 细长线状结构，宽度不一，边缘清晰 |
| 2 | 剥落 | Spalling | 表层混凝土脱落，形成坑洞或片状缺失 | 局部凹陷，边缘不规则，可能暴露内部材料 |

> ✅ 所有标注均以 `*.xml` 文件存储，每个图像对应一个 XML 文件，包含边界框（Bounding Box）坐标及类别。

---

### 📁 数据集目录结构-博主建议（VOC标准格式示例）

```
tunnel_defect_dataset/
├── JPEGImages/           # 存放所有原始图像 (*.jpg)
│   ├── img_001.jpg
│   ├── img_002.jpg
│   └── ...
├── Annotations/          # 存放PASCAL VOC格式标注文件 (*.xml)
│   ├── img_001.xml
│   ├── img_002.xml
│   └── ...
└── ImageSets/Main/       # 训练集、测试集划分文件（可选）
    ├── train.txt         # 训练图像列表（不含扩展名）
    ├── test.txt          # 测试图像列表
    └── val.txt           # 验证集列表（如有）
```

---

### 🔢 数据划分建议（可自定义）

| 划分类型 | 比例 | 图像数量（约） | 用途 |
|---------|------|----------------|------|
| 训练集（train） | 70% | ~722 张 | 模型参数学习 |
| 验证集（val） | 15% | ~155 张 | 超参数调优、早停判断 |
| 测试集（test） | 15% | ~154 张 | 最终性能评估 |

> 💡 注：实际划分需生成 `ImageSets/Main/*.txt` 文件，仅写入图像文件名（如 `img_001`）。

---

### 🛠️ 支持的模型与框架

| 框架 | 是否支持 | 说明 |
|------|----------|------|
| YOLOv5/v8/v11 | ✅ | 需将 VOC 转为 YOLO 格式（TXT） |
| Faster R-CNN | ✅ | 原生支持 VOC 格式（PyTorch MMDetection / Detectron2） |
| SSD | ✅ | 可直接读取 VOC 数据 |
| RetinaNet | ✅ | 支持 VOC 输入 |
| Mask R-CNN | ⚠️ | 可用于实例分割扩展 |

---
以下文字及代码仅供参考学习使用。

### 🔄 格式转换提示（VOC → YOLO）

需用于 YOLO 系列模型，需进行以下转换：
1. 解析每个 `.xml` 文件中的 `<object>` 字段。
2. 提取类别名和边界框（xmin, ymin, xmax, ymax）。
3. 归一化坐标并映射到对应类别 ID。
4. 生成同名 `.txt` 文件，每行格式为：`class_id x_center y_center width height`

---

### 📈 推荐评估指标

| 指标 | 说明 |
|------|------|
| mAP@0.5 | IoU=0.5 时的平均精度，常用主指标 |
| Precision | 查准率：正确检出缺陷占总检出数比例 |
| Recall | 查全率：检出缺陷占真实缺陷总数比例 |
| F1-Score | Precision 和 Recall 的调和平均 |
| PR 曲线 | 各类别精确率-召回率曲线 |

---
以下是针对 **1031张隧道裂缝检测数据集（VOC格式，3类：渗漏、裂缝、剥落）** 的完整解决方案，包含：

- ✅ VOC 转 YOLO 格式代码
- ✅ YOLOv8 训练代码
- ✅ 推理与可视化
- ✅ 构建完整的“隧道病害智能检测系统”示例

---

## 📦 一、项目结构建议

```
tunnel_defect_detection/
├── data/
│   ├── VOC/                          # 原始PASCAL VOC数据
│   │   ├── JPEGImages/               # 图像 *.jpg
│   │   ├── Annotations/              # XML标注文件
│   │   └── ImageSets/Main/           # train.txt, test.txt
│   └── YOLO/                         # 转换后的YOLO格式
│       ├── images/
│       │   ├── train/
│       │   └── test/
│       └── labels/
│           ├── train/
│           └── test/
├── data.yaml                         # YOLO配置文件
├── voc_to_yolo.py                    # VOC转YOLO脚本
├── train_yolov8.py                   # YOLOv8训练主程序
├── predict.py                        # 单图/视频预测
├── visualize_dataset.py              # 可视化标注检查
└── system_demo.py                    # 隧道病害检测系统演示
```

---

## 🔄 二、VOC 转 YOLO 格式代码：`voc_to_yolo.py`

```python
# voc_to_yolo.py
import os
import xml.etree.ElementTree as ET
from glob import glob
from pathlib import Path

def convert_voc_to_yolo(voc_dir, output_dir):
    """
    将PASCAL VOC格式转换为YOLO格式
    :param voc_dir: VOC根目录，含JPEGImages, Annotations, ImageSets
    :param output_dir: 输出YOLO格式目录
    """
    classes = ['seepage', 'crack', 'spalling']  # 对应 渗漏、裂缝、剥落
    class_to_id = {cls: i for i, cls in enumerate(classes)}

    img_dir = os.path.join(voc_dir, 'JPEGImages')
    ann_dir = os.path.join(voc_dir, 'Annotations')
    sets_dir = os.path.join(voc_dir, 'ImageSets', 'Main')

    os.makedirs(os.path.join(output_dir, 'images/train'), exist_ok=True)
    os.makedirs(os.path.join(output_dir, 'images/test'), exist_ok=True)
    os.makedirs(os.path.join(output_dir, 'labels/train'), exist_ok=True)
    os.makedirs(os.path.join(output_dir, 'labels/test'), exist_ok=True)

    def process_split(split_name):
        split_file = os.path.join(sets_dir, f"{split_name}.txt")
        if not os.path.exists(split_file):
            print(f"[!] 分割文件不存在: {split_file}")
            return

        with open(split_file, 'r') as f:
            image_ids = [line.strip() for line in f.readlines()]

        for img_id in image_ids:
            img_path = os.path.join(img_dir, f"{img_id}.jpg")
            ann_path = os.path.join(ann_dir, f"{img_id}.xml")

            # 复制图像到目标目录
            dst_img_dir = 'train' if 'train' in split_name else 'test'
            dst_img_path = os.path.join(output_dir, 'images', dst_img_dir, f"{img_id}.jpg")
            if os.path.exists(img_path):
                from shutil import copyfile
                copyfile(img_path, dst_img_path)

            # 解析XML并生成YOLO标签
            if not os.path.exists(ann_path):
                continue

            tree = ET.parse(ann_path)
            root = tree.getroot()
            size = root.find('size')
            w = int(size.find('width').text)
            h = int(size.find('height').text)

            yolo_lines = []
            for obj in root.findall('object'):
                cls_name = obj.find('name').text.lower().strip()
                if cls_name not in class_to_id:
                    print(f"⚠️ 忽略未知类别: {cls_name}")
                    continue

                cls_id = class_to_id[cls_name]
                bbox = obj.find('bndbox')
                xmin = float(bbox.find('xmin').text)
                ymin = float(bbox.find('ymin').text)
                xmax = float(bbox.find('xmax').text)
                ymax = float(bbox.find('ymax').text)

                # 归一化
                x_center = ((xmin + xmax) / 2) / w
                y_center = ((ymin + ymax) / 2) / h
                bw = (xmax - xmin) / w
                bh = (ymax - ymin) / h

                yolo_lines.append(f"{cls_id} {x_center:.6f} {y_center:.6f} {bw:.6f} {bh:.6f}")

            # 写入 .txt 文件
            dst_label_dir = 'train' if 'train' in split_name else 'test'
            label_path = os.path.join(output_dir, 'labels', dst_label_dir, f"{img_id}.txt")
            with open(label_path, 'w') as f:
                f.write('\n'.join(yolo_lines))

    # 处理训练集和测试集
    process_split('train')
    process_split('test')
    process_split('val')  # 若有验证集

    print("✅ VOC → YOLO 转换完成！")
    print(f"📊 类别映射: {class_to_id}")

if __name__ == "__main__":
    voc_to_yolo(voc_dir="data/VOC", output_dir="data/YOLO")
```

---

## 📄 三、`data.yaml` 配置文件

```yaml
# data.yaml
train: ../data/YOLO/images/train
test: ../data/YOLO/images/test

nc: 3

names: ['seepage', 'crack', 'spalling']
```

> ⚠️ 确保路径相对于 `runs/detect/expX/weights` 正确。

---

## 🚀 四、YOLOv8 完整训练代码：`train_yolov8.py`

```python
# train_yolov8.py
from ultralytics import YOLO
import torch
import os
from datetime import datetime

# ========================
# 参数设置
# ========================
MODEL_NAME = "yolov8m.pt"                # 推荐 m 模型平衡精度与速度
DATA_CONFIG = "data.yaml"
PROJECT_NAME = "runs/tunnel_defect"
EXPERIMENT_NAME = f"exp_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
EPOCHS = 150
BATCH_SIZE = 16
IMG_SIZE = 640
DEVICE = 0 if torch.cuda.is_available() else 'cpu'

# ========================
# 模型加载
# ========================
print("🚧 开始训练 隧道病害检测模型...")
print(f"📦 使用模型: {MODEL_NAME}")
print(f"📊 数据集配置: {DATA_CONFIG}")
print(f"🎯 图像尺寸: {IMG_SIZE}, Batch Size: {BATCH_SIZE}, Epochs: {EPOCHS}")
print(f"📍 运行设备: {'GPU' if DEVICE != 'cpu' else 'CPU'}")

model = YOLO(MODEL_NAME)

# ========================
# 开始训练
# ========================
results = model.train(
    data=DATA_CONFIG,
    epochs=EPOCHS,
    batch=BATCH_SIZE,
    imgsz=IMG_SIZE,
    device=DEVICE,
    project=PROJECT_NAME,
    name=EXPERIMENT_NAME,
    save=True,
    save_period=10,
    exist_ok=False,

    # 数据增强
    hsv_h=0.015,
    hsv_s=0.7,
    hsv_v=0.4,
    degrees=10.0,
    translate=0.2,
    scale=0.5,
    shear=2.0,
    flipud=0.0,
    fliplr=0.5,
    mosaic=1.0,
    mixup=0.1,

    # 优化器
    optimizer='AdamW',
    lr0=0.001,
    lrf=0.1,
    momentum=0.937,
    weight_decay=0.0005,

    # 提前停止
    patience=40,

    # 其他
    seed=42,
    workers=4,
    close_mosaic=20,
    val=True,
    verbose=True
)

print("✅ 训练完成！")
print(f"📈 日志和模型保存在: {os.path.join(PROJECT_NAME, EXPERIMENT_NAME)}")
print(f"📁 最佳模型路径: {os.path.join(PROJECT_NAME, EXPERIMENT_NAME)}/weights/best.pt")
```

---

## 🔍 五、标注可视化工具：`visualize_dataset.py`

用于检查转换后标签是否正确。

```python
# visualize_dataset.py
import cv2
import numpy as np
import os

def draw_yolo_boxes(image_path, label_path, names, class_colors=None):
    img = cv2.imread(image_path)
    h, w = img.shape[:2]

    if class_colors is None:
        class_colors = {}
        for i in range(len(names)):
            color = tuple(np.random.randint(0, 255, 3).tolist())
            class_colors[i] = color

    with open(label_path, 'r') as f:
        for line in f.readlines():
            parts = line.strip().split()
            cls_id = int(parts[0])
            cls_name = names[cls_id]
            x_center, y_center, bw, bh = map(float, parts[1:])
            x1 = int((x_center - bw / 2) * w)
            y1 = int((y_center - bh / 2) * h)
            x2 = int((x_center + bw / 2) * w)
            y2 = int((y_center + bh / 2) * h)
            color = class_colors[cls_id]
            cv2.rectangle(img, (x1, y1), (x2, y2), color, thickness=2)
            cv2.putText(img, cls_name, (x1, y1 - 10), cv2.FONT_HERSHEY_SIMPLEX, 0.6, color, 2)

    cv2.imshow("YOLO Labels", img)
    cv2.waitKey(0)
    cv2.destroyAllWindows()

if __name__ == "__main__":
    names = ['seepage', 'crack', 'spalling']
    sample_img = "data/YOLO/images/train/example.jpg"
    sample_label = "data/YOLO/labels/train/example.txt"
    draw_yolo_boxes(sample_img, sample_label, names)
```

---

## ▶️ 六、推理预测代码：`predict.py`

```python
# predict.py
from ultralytics import YOLO
import cv2

# 加载最佳模型
model = YOLO("runs/tunnel_defect/exp_*/weights/best.pt")  # 自动匹配最新实验
names = model.names  # 获取类别名: ['seepage', 'crack', 'spalling']

# 颜色映射
colors = {
    'seepage': (0, 0, 255),      # 红色 - 渗漏
    'crack': (0, 255, 255),      # 黄色 - 裂缝
    'spalling': (255, 0, 0)      # 蓝色 - 剥落
}

def predict_image(img_path):
    results = model(img_path, conf=0.3)
    result = results[0]
    orig_img = result.orig_img.copy()

    for box in result.boxes:
        xyxy = box.xyxy[0].cpu().numpy().astype(int)
        cls_id = int(box.cls[0])
        conf = float(box.conf[0])
        cls_name = names[cls_id]
        color = colors.get(cls_name, (255, 255, 255))

        # 绘制框
        cv2.rectangle(orig_img, (xyxy[0], xyxy[1]), (xyxy[2], xyxy[3]), color, 2)
        # 添加标签
        label = f"{cls_name}: {conf:.2f}"
        cv2.putText(orig_img, label, (xyxy[0], xyxy[1] - 10),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.6, color, 2)

    cv2.imshow("Tunnel Defect Detection", orig_img)
    cv2.waitKey(0)
    cv2.destroyAllWindows()

def predict_video(source=0):
    cap = cv2.VideoCapture(source)
    while cap.isOpened():
        ret, frame = cap.read()
        if not ret:
            break

        results = model(frame, conf=0.3)
        result = results[0]
        annotated_frame = result.plot()  # 使用内置plot更高效

        cv2.imshow("Tunnel Defect Detection - Live", annotated_frame)
        if cv2.waitKey(1) & 0xFF == ord('q'):
            break

    cap.release()
    cv2.destroyAllWindows()

if __name__ == "__main__":
    # 单图检测
    predict_image("test_images/tunnel_01.jpg")

    # 实时摄像头检测（按 q 退出）
    # predict_video(0)

    # 视频文件检测
    # predict_video("videos/tunnel_inspection.mp4")
```

---

## 💡 七、构建“隧道病害智能检测系统”：`system_demo.py`

```python
# system_demo.py
import json
from datetime import datetime
from ultralytics import YOLO
import cv2
import os

class TunnelDefectSystem:
    def __init__(self, model_path="runs/tunnel_defect/exp_*/weights/best.pt"):
        self.model = YOLO(model_path)
        self.report_data = []

    def detect_single_image(self, img_path, output_dir="output/detections"):
        os.makedirs(output_dir, exist_ok=True)
        filename = os.path.basename(img_path)
        results = self.model(img_path, conf=0.3)[0]

        defect_count = {"seepage": 0, "crack": 0, "spalling": 0}
        for box in results.boxes:
            cls_name = self.model.names[int(box.cls)]
            defect_count[cls_name] += 1

        # 保存带框图像
        annotated_img = results.plot()
        cv2.imwrite(os.path.join(output_dir, filename), annotated_img)

        # 记录报告
        report_item = {
            "filename": filename,
            "timestamp": datetime.now().isoformat(),
            "defects": defect_count,
            "image_path": os.path.join(output_dir, filename)
        }
        self.report_data.append(report_item)

        print(f"✅ 检测完成: {filename} | 缺陷数: {sum(defect_count.values())}")
        return report_item

    def generate_report(self, output_path="output/report.json"):
        os.makedirs("output", exist_ok=True)
        with open(output_path, 'w', encoding='utf-8') as f:
            json.dump(self.report_data, f, indent=2, ensure_ascii=False)
        print(f"📋 报告已生成: {output_path}")

    def batch_detect(self, image_folder):
        supported_ext = ('.jpg', '.jpeg', '.png')
        for file in os.listdir(image_folder):
            if file.lower().endswith(supported_ext):
                img_path = os.path.join(image_folder, file)
                self.detect_single_image(img_path)

# 示例使用
if __name__ == "__main__":
    system = TunnelDefectSystem()

    # 批量检测
    system.batch_detect("test_images/")

    # 生成JSON报告
    system.generate_report()
```

---

## 📊 八、评估命令（命令行）

```bash
yolo task=detect mode=val model=runs/tunnel_defect/exp_*/weights/best.pt data=data.yaml plots=True
```

输出包括：
- `mAP@0.5`, `mAP@0.5:0.95`
- 各类别 Precision/Recall
- 混淆矩阵、PR曲线、F1曲线等

---




