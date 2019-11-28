## 用例

### 根据参与者识别的用例

如果考虑EAS的核心业务流程，可以初步识别出如下参与者：
* 集团决策者
* 市场人员
* 子公司
* 财务
* 人事专员
* 招聘专员
* 人力资源总监
* 面试官
* 项目管理办公室
* 项目经理
* 项目成员
* 员工
* 部门经理
* 服务中心

#### 市场人员的用例图

市场人员作为市场部员工，全程参与了从市场需求、客户洽谈到合同签署的整个市场活动全过程。因此，市场人员参与的用例几乎涵盖了客户关系管理与市场需求两个核心子领域。这些用例关系如下图所示：
![市场人员的用例图](https://github.com/agiledon/eas-ddd/wiki/images/usecases/sales-cases.png)

#### 子公司的用例图

子公司在EAS中，主要作为需求的承担者。承担需求的工作属于项目管理的范畴，真正的参与者是项目经理和项目成员。在核心业务流程中，当市场人员在创建了市场需求后，要由该需求的承担者即子公司负责评估，签订合同时，也需要子公司确认。此时，子公司会以部门作为整体参与到领域场景中，用例图为：
![子公司的用例图](https://github.com/agiledon/eas-ddd/wiki/images/usecases/company-cases.png)

#### 财务的用例图

财务中心的“财务”参与者也参与了市场需求的核心业务流程：
![财务的用例图](https://github.com/agiledon/eas-ddd/wiki/images/usecases/finacial-cases.png)

#### 人事专员的用例图

我将人力资源部中负责管理员工信息的参与者定义为“人事专员”，员工的基本信息管理与考勤都由他（她）来负责。其用例图为：
![人事专员的用例图](https://github.com/agiledon/eas-ddd/wiki/images/usecases/hr-cases.png)

#### 招聘专员的用例图

负责招聘的人力资源部员工被定义为“招聘专员”，用例图如下所示：
![招聘专员的用例图](https://github.com/agiledon/eas-ddd/wiki/images/usecases/recuitor-cases.png)

招聘专员在制定或修改招聘计划之后，需要由人力资源总监对计划进行审核。这是两个不同的参与者，人力资源总监的用例图为：
![人力资源总监的用例图](https://github.com/agiledon/eas-ddd/wiki/images/usecases/hr-manager-cases.png)

除了招聘专员会参与面试过程之外，人力资源部之外的其他员工可能会作为面试官参与面试。无论是招聘专员，还是面试官，都需要在面试之后输入面试记录与面试结果，故而引入了“面试官”参与者：
![面试官的用例图](https://github.com/agiledon/eas-ddd/wiki/images/usecases/reviewer-cases.png)

#### 员工的用例图

集团的每一名员工都需要考勤和填报工作日志。注意在下图，我没有像人事专员与人力资源总监那样，将员工和部门经理定义为两个完全独立的参与者，而是采用泛化关系表达。**仔细体味这之间的微妙差别。**人力资源总监可以审核招聘计划，但却不会直接去制定或修改招聘计划，他（她）与人事专员之间有一个比较明显的层级关系，对应的是不同的权限。而部门经理就是一名员工，这种泛化关系是确定无疑的。
![员工的用例图](https://github.com/agiledon/eas-ddd/wiki/images/usecases/employee-cases.png)

#### 工作日志定时器的用例图

这里还有一个特殊的参与者，在之前识别参与者时被忽略了，那就是提醒填报工作日志的定时器：
![定时器的用例图](https://github.com/agiledon/eas-ddd/wiki/images/usecases/timer-cases.png)

#### 项目管理办公室的用例图

项目管理办公室是以部门作为参与者在项目管理场景中出现，它是整个项目的发起者、评审者，也只有它才有权终止项目或结束项目。项目管理办公室参与了整个项目管理流程的监督，但并不参与项目的具体活动：
![项目管理办公室的用例图](https://github.com/agiledon/eas-ddd/wiki/images/usecases/pmo-cases.png)

#### 项目成员的用例图

项目成员与项目经理之间存在泛化关系，因为当项目经理在创建（编辑）一个问题（Issue）时，就是作为一名项目成员执行的操作。二者的差异还是角色不同导致的权限差异。项目成员的用例图如下所示：
![项目成员的用例图](https://github.com/agiledon/eas-ddd/wiki/images/usecases/team-member-cases.png)

#### 项目经理的用例图

![项目经理的用例图](https://github.com/agiledon/eas-ddd/wiki/images/usecases/pm-cases.png)

#### 服务中心的用例图

“服务中心”也是一个部门作为领域场景的参与者，该参与者的用例非常清晰，就是针对工位和硬件资源的管理：
![服务中心的用例图](https://github.com/agiledon/eas-ddd/wiki/images/usecases/service-cases.png)

#### 集团决策者的用例图

最后是“集团决策者”，该参与者的用例主要是查看表达供需关系的统计报表：
![集团决策者的用例图](https://github.com/agiledon/eas-ddd/wiki/images/usecases/ceo-cases.png)