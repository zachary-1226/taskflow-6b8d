# TaskFlow

一个用于个人任务管理的高效后台服务 API 系统。

## 快速开始

### 1. 安装依赖
```bash
pip install -r requirements.txt
```

### 2. 数据迁移
```bash
cd tasklist
python task_engine.py makemigrations
python task_engine.py migrate
```

### 3. 启动服务
```bash
python task_engine.py runserver
```

### 4. 运行测试
```bash
cd ..
pytest
```