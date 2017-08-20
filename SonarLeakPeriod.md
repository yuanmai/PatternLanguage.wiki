## 问题
在一个有大量技术债务的项目如何让开发人员着重关注新增技术债务？

## 作用力
在一个有大量技术债务的项目中，马上偿还所有债务并不现实；但至少能保证新写的代码不增加额外债务。需要一种方式区分新老债务。

## 解决方案
通过设置 [Leak Period](https://docs.sonarqube.org/display/SONARQUBE56/Setting+the+leak+period)，可以和老债务做切割，从而让 Sonar 能区分新老债务。 