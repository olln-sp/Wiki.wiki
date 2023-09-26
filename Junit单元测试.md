- 测试分类：  
  1.黑盒测试：不用写代码，给输入，对比输出和预期  
  2.白盒测试：要写代码，看程序执行流程
- Junit使用（白盒测试）
  - 步骤：
    1. 定义一个测试类（测试用例）
       - 测试类名：被测试名：被测试的类名Test  CalculatorTest
       - 包名：xxx.xxx.xx.test  cn.itcast.test  
    2. 定义测试方法：可以独立运行
       - 方法名：test测试的方法名  testAdd()
       - 返回值：void
       - 参数列表：空参
    3.给方法加@Test
    4.导入junit依赖环境
  - 判定结果：
    - 红色：失败
    - 绿色：成功
    - 一般会使用断言
      - Assert.assertEquals(期望的结果,运算的结果);