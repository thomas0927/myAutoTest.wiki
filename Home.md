Welcome to the myAutoTest wiki!

# 我的自动化测试

## 目标
1. 将自动化测试的数据和用例分离
1. 数据按照指定规则进行组织，以达到用例的最大通用性
1. 数据可以持续扩展，是场景中情景维度的扩充
1. 用例用于描述不同的场景，是交易种类的延伸

## 如何使用这个应用
### 应用说明
1. 这个应用使用的是testng的6.13.1及spring-boot进行搭建的
1. 在应用的myAutoTest/src/test/java/com/umpay/autotest/目录下添加你的测试用例，用例可以继承AbstractBaseTest抽象类，或者在次目录下添加新的测试用例，并通过dataprovider提供支持用例的数据
```
        /**
	 * description:这里我们设置了单个用例的超时时间为2秒，通过外部{@link TestDemoDataProvider }获取测试数据
	 * @param params
	 * <ol>
	 * <li>预期结果
	 * <li>输入数据
	 * <li>请求地址
	 * <li>环境参数
	 * <li>提示说明，用于描述该数据覆盖的测试点，也是报错时方便定位问题的信息
	 * </ol>
	 * @throws Exception
	 * @author      <a href="mailto:zhangming@umfintech.com">Thomas Zhang</a>
	 * @version     1.0
	 * @date        2018年1月11日下午9:05:34
	 */
	@Test(timeOut=2000,dataProvider="<font color=red>**dataProvider_req**</font>",dataProviderClass=<font color=red>**TestDemoDataProvider.class**</font>)
	public void testUseCase(Object[] params) throws Exception {
		assembleData(params);
		String result = getJsonPost(reqParams);
		resultAssert(params[0],result);

	}
```
1. 在应用的myAutoTest/src/test/java/com/umpay/autotest/dataprovider/目录下添加你的测试数据，可以参考Demo类**TestDemoDataProvider**，其中测试数据格式遵循

```
        /**
	 * description :
	 * <br>数据说明：数据分为三部分，并使用json串封装
	 * <ol>
	 * <li>预期结果
	 * <li>输入数据
	 * <li>请求地址
	 * <li>环境参数
	 * <li>提示说明，用于描述该数据覆盖的测试点，也是报错时方便定位问题的信息
	 * </ol>
	 * <li>
	 * @return
	 * @throws Exception
	 * @author Thomas Zhang
	 * @version 1.0
	 * @date 2015年8月10日下午4:08:41
	 */
	@DataProvider(name = "<font color=red>**dataProvider_req**</font>")
	public static Object[][] reqData() throws Exception {
		//RS to object
		return new Object[][] {
			new Object[] {new Object[] { "{expected}","{input}","{url}","{environment params}","我的第一个自动化测试Demo" }},
		};
	}
```

