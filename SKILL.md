# learning-report

查询和分析员工学习进度的 Skill，支持按用户名、部门名或新员工状态筛选，自动生成学习完成率、考试通过率和综合评价。

## 参数

- `userName` (string, 可选): 用户名，支持模糊查询
- `deptName` (string, 可选): 部门名称，支持模糊查询
- `isNew` (string, 可选): 是否只查询新员工（'1'=是，'0'=否）

## 环境变量

使用前需配置以下环境变量：

- `BASE_URL`: API 基础地址（默认：https://opendev.soke.cn）
- `APP_KEY`: 应用密钥（必需）
- `APP_SECRET`: 应用密钥（必需）
- `CORP_ID`: 企业ID（必需）

## 使用示例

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

## 返回格式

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

## 评价标准

- **优秀**: 必修课完成率 ≥ 80% 且 考试通过率 ≥ 80%
- **良好**: 必修课完成率 ≥ 60% 且 考试通过率 ≥ 60%
- **一般**: 必修课完成率 ≥ 40%
- **待改进**: 必修课完成率 < 40%

## 技术实现

- 使用 Node.js 原生 HTTPS 模块
- 支持模糊查询和多条件组合
- 自动计算完成率和通过率
- 提供汇总统计和详细分析
