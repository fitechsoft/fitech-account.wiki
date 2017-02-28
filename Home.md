# Fitech Account开发记录 ======

## 准备

### 工具
* [IntelliJ IDEA](https://www.jetbrains.com/idea/)
* [Maven](https://maven.apache.org/)
* 创建[Git仓库](https://github.com/fitechsoft/fitech-account.git)

## 领域对象

目前广泛接受的业务逻辑层（分层模式设计）多采用[领域对象](https://martinfowler.com/eaaCatalog/domainModel.html)模式设计。如何厘清一个业务应用系统中的领域对象及其间关系并不是一个简单的工作，这项工作一般而言需要产出如下图所示的一个领域对象模型(下图待更新)。

<uml>
package com.fitech.base.model {
  class FBEntity 
  class FBSubject
  class FBObject
}

package com.fitech.account.model {
  abstract class FAObject
  abstract class FAReport
  abstract class FARow
  class FAField
  abstract class FAReportTemplate
  abstract class FARowTemplate
  class FAFieldType
}

package com.fitech.account.ledger.model {
  class FALedgerReport
  class FALedgerRow
  class FALedgerReportTemplate
  class FALedgerRowTemplate
}

FBEntity <|-- FBObject
FBEntity <|-- FBSubject

FBObject <|-- FAObject
FAObject <|-- FAReport
FAObject <|-- FARow
FAObject <|-- FAField
FAObject <|-- FAReportTemplate
FAObject <|-- FARowTemplate
FAObject <|-- FAFieldType


FAReport <|-- FALedgerReport
FARow <|-- FALedgerRow
FAReportTemplate <|-- FALedgerReportTemplate
FARowTemplate <|-- FALedgerRowTemplate

FAReport "1" *-- "many" FARow : cotains >
FARow "1" *-- "many" FAField : cotains >
FAField "1" --> FAFieldType : comes from >
FAReport "1" --> "0..1" FAReportTemplate : associates >
FARow "1" --> "1" FARowTemplate : comes from >
FAReportTemplate "1" *-- "1" FARowTemplate : contains <
FARowTemplate "1" *-- "many" FAFieldType : contains >

</uml>

这些对象的建模过程是设计开发团队与用户（领域专家）通过反复讨论达成认知一致后形成的。这个讨论过程可以从高层需求表达的用例开始，从中慢慢挖掘出所期待的领域对象模型。例如在Fitech Account的例子中,首先可以画出用例模型。

## 用例模型
<uml>


:User: as User
:Template Admin: as TemplateAdmin
:Source DB: as DB

User <|-- TemplateAdmin

TemplateAdmin --> (Define report templates manually)
TemplateAdmin --> (Extract report templates from existing database schemas)
DB --> (Extract report templates from existing database schemas)
User --> (Create a new report from some report template)
User ---> (Generate a new row in one report and fill in data into it)
User --> (Import data from existing database into a report)  
DB --> (Import data from existing database into a report)  

</uml>

通过用例分析（此处现在只讨论行式报文），可发现系统中存在至少3个概念性名词：

* 报文模板（Report Template）
* 报文（Report）
* 报文行数据（Report Row）

以及两项关键性活动
* 创建（或提取）报文模板
* 生成报文
* 插入新报告行数据或导入报文行数据

其中，报文概念中隐含了两个概念：每个报文是多个行数据（Row）的集合，每一行中包含多个字段（Field）。创建报文模板中隐含了一个概念：所谓模板指的是定义了相应报文的行应该包含什么样的数据，也就是说实际上一个报文模板就是报文的行数据模板（Row Template）。

## 过程模型
为更加清晰地刻画这些概念之间的关系，我们可以进一步画出系统运行时过程图。

<uml>

actor TemplateAdmin as "Template Admin" 


TemplateAdmin->ReportTemplateFactory: createReportTemplate
ReportTemplateFactory->ReportTemplate: create
ReportTemplate->RowTemplateFactory: createRowTemplate
RowTemplateFactory->RowTemplate: create
RowTemplate-->RowTemplateFactory: return the instance
RowTemplateFactory-->ReportTemplate: return the row template instance
ReportTemplate-->ReportTemplateFactory: return the instance
ReportTemplateFactory-->TemplateAdmin: return the report template instance
</uml>

上图描述用户**创建一个报文模板**的过程。然后，用户进行**报文模板配置**过程。

<uml>
actor TemplateAdmin as "Template Admin" 

  TemplateAdmin->ReportTemplate: startDefining
    loop n times
      TemplateAdmin->FieldFactory: listAllFieldTypes
      FieldFactory-->TemplateAdmin: allFieldTypes
      TemplateAdmin->FieldFactory: create specific field instance
      FieldFactory-->TemplateAdmin: return the field instance 
      TemplateAdmin->ReportTemplate: addField
      ReportTemplate->RowTemplate: addField
    end
  TemplateAdmin->ReportTemplate: endDefining

</uml>