# 学习进度分析 Skill

这是一个用于查询和分析员工学习进度的小龙虾（OpenClaw）Skill。

## 功能特性

- 按用户名查询学习进度
- 按部门名查询学习进度
- 筛选新员工学习情况
- 自动分析学习完成率和考试通过率
- 提供综合评价和改进建议

## 环境变量配置

在使用此 Skill 前，需要配置以下环境变量：

```bash
BASE_URL=https://open-dev.eduto.com  # API 基础地址（可选，有默认值）
APP_KEY=your_app_key_here            # 应用密钥（必需）
APP_SECRET=your_app_secret_here      # 应用密钥（必需）
CORP_ID=your_corp_id_here            # 企业ID（必需）
```

### 配置方式

1. 复制 `.env.example` 为 `.env`
2. 填入实际的配置值
3. 确保 `.env` 文件已加载到运行环境

## 使用方法

### 参数说明

- `userName` (可选): 用户名，支持模糊查询
- `deptName` (可选): 部门名称，支持模糊查询
- `isNew` (可选): 是否只查询新员工（'1'=是，'0'=否）

### 使用示例

```javascript
// 查询特定用户
{ userName: "张三" }

// 查询特定部门
{ deptName: "技术部" }

// 查询所有新员工
{ isNew: "1" }

// 查询技术部的新员工
{ deptName: "技术部", isNew: "1" }

// 查询所有学员
{}
```

## 返回数据格式

```json
{
  "success": true,
  "summary": {
    "totalUsers": 10,
    "avgRequiredCompletion": "75.50%",
    "avgExamPass": "82.30%",
    "excellentCount": 3,
    "goodCount": 4,
    "averageCount": 2,
    "needImproveCount": 1
  },
  "details": [
    {
      "name": "张三",
      "userId": "123456",
      "department": "技术部/研发组",
      "position": "工程师",
      "isNew": "否",
      "hireDate": "2023-01-15",
      "stats": {
        "assignedCourses": "10",
        "completedRequired": "8",
        "completedElective": "5",
        "enrolledElective": "6",
        "passedExams": "7",
        "failedExams": "1"
      },
      "analysis": {
        "requiredCompletionRate": "80.00",
        "electiveCompletionRate": "83.33",
        "examPassRate": "87.50",
        "level": "优秀",
        "evaluation": "学习态度积极，完成度高，考试通过率优秀，建议继续保持。"
      }
    }
  ]
}
```

## 评价等级标准

- **优秀**: 必修课完成率 ≥ 80% 且 考试通过率 ≥ 80%
- **良好**: 必修课完成率 ≥ 60% 且 考试通过率 ≥ 60%
- **一般**: 必修课完成率 ≥ 40%
- **待改进**: 必修课完成率 < 40%

## 技术栈

- Node.js
- HTTPS 原生模块
- OpenClaw Skill 规范

## 注意事项

1. 确保网络可以访问教育平台 API
2. 妥善保管 API 密钥，不要提交到版本控制系统
3. 建议将 `.env` 添加到 `.gitignore`
