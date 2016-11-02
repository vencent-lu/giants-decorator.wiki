



















<center>'''使用手册'''</center>

<center></center>

<center>Decorator</center>

<center>'''Java Application Framework'''</center>



<center>'''1.1'''</center>













<center>Copyright © 2012 - 2014 Vencent. All Rights Reserved</center>





















'''目录'''

[ 1    前言    5]

[ 2    Decorator介绍    5]

[ 2.1    Decorator是什么    5]

[ 2.2    Decorator特性    5]

[ 3    创建第一个Decorator应用    5]

[ 3.1    下载安装    6]

[ 3.1.1    工具包说明    6]

[ 3.1.2    下载方式    6]

[ 3.2    HelloWorld    7]

[ 3.2.1    创建Web应用    7]

[ 3.2.2    在Servlet中使用Decorator    8]

[ 3.2.3    定义模板文件    9]

[ 3.2.4    运行    9]

[ 3.3    增加动态块标记    10]

[ 3.3.1    新建Person对象    10]

[ 3.3.2    修改Servlet    12]

[ 3.3.3    修改模板    14]

[ 3.3.4    运行    14]

[ 4    输出占位标记    17]

[ 5    参数    17]

[ 5.1    变量    17]

[ 5.2    全局变量    17]

[ 5.3    定值    17]

[ 5.4    对象    18]

[ 5.5    数组    18]

[ 5.6    函数    18]

[ 5.7    条件表答式    19]

[ 5.8    四则运算    19]

[ 6    函数    19]

[ 6.1    strLimit(String string, Integer threshold, String postfix)    19]

[ 6.2    strFormat(String string, Map arguments)    20]

[ 6.3    replace(Object value, Map replaceMap)    20]

[ 6.4    dateFormat(Date date, String format)    21]

[ 6.5    currentDateTime()    21]

[ 6.6    addDateTime(Date date, String calendarField, Integer increment)    21]

[ 6.7    numberFormat(Number num, String format)    22]

[ 6.8    collectionUnion(List arrayList)    22]

[ 6.9    listUnion(List arrayList)    23]

[ 6.10    include(String file, String component)    23]

[ 6.11    getHeadTags(String file, String tag)    23]

[ 6.12    url(String url, String filePath)    24]

[ 6.13    src(String url)    24]

[ 6.14    paging(String pagingWidget, String pageActionUrl, Integer pageNumCount, Page page)    25]

[ 6.15    getWidgetCode(String widgetName, String type)    26]

[ 6.16    size(Object value)    26]

[ 6.17    urlEncoder(String str, String enc)    26]

[ 6.18    jsonObject(Object object)    27]

[ 6.19    getArrayElement(Object value, Integer index)    27]

[ 6.20    toString(Object object)    27]

[ 6.21    自定义函数    27]

[ 6.21.1    实现函数处理Handler Class    28]

[ 6.21.2    增加自定义函数配置    29]

[ 7    动态块标记    29]

[ 7.1    tag    29]

[ 7.2    object    30]

[ 7.3    forEach    31]

[ 7.4    forNum    32]

[ 7.5    if    32]

[ 7.6    when    33]

[ 7.7    otherwise    34]

[ 7.8    choose    34]

[ 7.9    paging    35]

[ 7.10    自定义动态块    36]

[ 7.10.1    实现动态块处理Handler Class    37]

[ 7.10.2    增加自定义块配置    37]

[ 8    组件    38]

[ 8.1    preview    38]

[ 8.2    preview-full    38]

[ 8.3    preview-simple    38]

[ 8.4    preview-simple-1    39]

[ 8.5    preview-simple-2    39]

[ 8.6    preview-simple-3    39]

[ 8.7    自定义组件    39]

[ 8.7.1    组件定义    39]

[ 8.7.2    组件使用    39]

[ 9    子域名配置    39]

[ 10    布局    40]

[ 10.1    模板框架定义    40]

[ 10.1.1    头信息 head    42]

[ 10.1.2    模板内容 body    42]

[ 10.2    Layout拦截器定义    42]

[ 10.3    header.html    42]

[ 10.4    footer.html    43]

[ 10.5    预览效果    43]

[ 11    MVC框架集成    43]

[ 11.1    Spring MVC集成    44]

[ 11.1.1    引入jar包    44]

[ 11.1.2    增加Decorator配置    44]

[ 11.1.3    在Controller中使用模板    45]

[ 11.2    Struts2集成    45]





# '''''''''前言'''

指南文档，主要用来帮助开发人员熟悉Decorator框架以及如何使用Decorator框架构建一个应用。

# '''Decorator介绍'''
## '''Decorator是什么'''

Decorator是一个基于java的模板引擎（template engine）。使用简单的模板语言（template language）来引用由java代码定义的对象。 模板语言是强大、直观，编译、执行速度非常快。模板使用注释（BEGIN-END）标记动态块，用${}标记输出占位符，与HTML语法完全兼容，能够在普通的HTML浏览器或编辑器正确显示，不需要任何第三方模板开发插件，既可实现所见及所得。

:# '''Decorator特性'''

Decorator模板引擎的产生是为了进一步提高前端开发效率和运行效率，从而节约研发成本，它主要提供如下特性：

# '''简洁'''：模板语法非常简单，只需掌握 输出占位标记 与 动态块标记，即可快速进行模板的开发。
# '''兼容'''：模板使用注释（BEGIN-END）标记动态块，用${}标记输出占位符，与HTML语法完全兼容，能够在普通的HTML浏览器或编辑器正确显示，不需要任何第三方模板开发插件，既可实现所见及所得。
# '''快速'''：模板初次执行时，将占位符与动态块解析成模板元素，并将模板元素放入缓存。当模板有更新，再重新解析模板元素，解析与渲染速度均比JSP快。
# '''扩展'''：提供函数与动态块的扩展接口，根据不同项目业务需求进行灵活扩展。
# '''集成'''：能与servlet、spring MVC、struts 等开源框架集成，并提供相应的集成工具类。
# '''创建第一个Decorator应用'''

下面将以一个Decorator的HelloWorld应用为例，介绍Decorator如何将数据渲染输出，并介绍占位标记与动态块标记的使用。

本HelloWorld应用是一个简单的应用：首先在模板里面输入message变量，再使用一个forEach块展示一个数组的数据，这就是Decorator的全部功能，其它功能都是在这两个基本功能上做的一些扩展，很简单吧！下面我们开始吧：

:# '''''''''下载安装'''

首先从Maven仓库下载如下jar包，如图：

[[image:]]

::# '''工具包说明'''
# '''<nowiki>commons-beanutils-1.8.3.ja</nowiki>r、<nowiki>commons-collections-3.2.1.ja</nowiki>r、<nowiki>commons-io-2.4.ja</nowiki>r、<nowiki>commons-lang-2.6.ja</nowiki>r、<nowiki>commons-logging-1.1.1.ja</nowiki>r'''：需要用到的公用工具类库。
# '''<nowiki>dom4j-1.6.1.ja</nowiki>r'''：通过dom4j解析XML配置文件。
# '''<nowiki>oro-2.0.8.ja</nowiki>r'''：Decorator底层使用Jakarta ORO提供的正规表答式解析工具解析模板。
# '''<nowiki>slf4j-api-1.6.6.ja</nowiki>r、<nowiki>logback-core-1.0.6.ja</nowiki>r、logback-classic<nowiki>-1.0.6.ja</nowiki>r'''：日志工具包。
# '''<nowiki>giants-common-1.1.ja</nowiki>r、<nowiki>giants-xmlmapping-1.1.ja</nowiki>r、<nowiki>giants-decorator-1.1.ja</nowiki>r'''：Decorator框架核心包。
#:# '''下载方式'''

Maven仓库地址：[http://125.70.230.48:9527/nexus http://125.70.230.48:9527/nexus] （内网 [http://192.168.0.146:9527/nexus http://192.168.0.146:9527/nexus]）

# 在Maven仓库中直接查找下载。

[[image:|554x225px]]

# 如果通过Maven构建项目，在pom文件中直接导入依赖的所有jar包，pom代码如下：

&lt;dependency&gt;

      &lt;groupId&gt;<nowiki>com.gi</nowiki>ants&lt;/groupId&gt;

      &lt;artifactId&gt;giants-decorator&lt;/artifactId&gt;

      &lt;version&gt;1.1&lt;/version&gt;

&lt;/dependency&gt;

:# '''HelloWorld'''
#:# '''创建Web应用'''

在Eclipse中创建Web项目并将所需工具包导入，项目结构如下图：

[[image:]]

如果只是在servlet中使用decorator渲染，只需引用需要的jar包及可。与其它MVC框架集成需要进行简单配置，具体配置方式后续再详细说明。



Template是模板存放的根目录。

::# '''在Servlet中使用Decorator'''

新建立HelloWorld<nowiki>Servlet.ja</nowiki>va在doGet方法中调用Decorator的TemplateFactory加载模板并进行渲染输出，代码如下：

'''package''' <nowiki>com.decotator.test.se</nowiki>rvlet;



'''import''' <nowiki>java.io</nowiki>.IOException;

'''import''' <nowiki>java.ut</nowiki>il.HashMap;

'''import''' <nowiki>java.ut</nowiki>il.Map;



'''import''' <nowiki>javax.se</nowiki>rvlet.ServletException;

'''import''' <nowiki>javax.servlet.an</nowiki>notation.WebServlet;

'''import''' <nowiki>javax.servlet.ht</nowiki>tp.HttpServlet;

'''import''' <nowiki>javax.servlet.ht</nowiki>tp.HttpServletRequest;

'''import''' <nowiki>javax.servlet.ht</nowiki>tp.HttpServletResponse;



'''import''' <nowiki>com.giants.decorator.co</nowiki>re.Template;

'''import''' <nowiki>com.giants.decorator.co</nowiki>re.TemplateFactory;

'''import''' <nowiki>com.giants.decorator.core.ex</nowiki>ception.TemplateException;



/**

 * Servlet implementation class HelloWorld

 */

@WebServlet("/<nowiki>HelloWorld.do</nowiki>")

'''public''' '''class''' HelloWorld '''extends''' HttpServlet {

    '''private''' '''static''' '''final''' '''long''' ''serialVersionUID'' = 1L;

    

    /**

     * '''@see''' HttpServlet#doGet(HttpServletRequest request, HttpServletResponse response)

     */

    '''protected''' '''void''' doGet(HttpServletRequest request,

            HttpServletResponse response) '''throws''' ServletException, IOException {

        '''try''' {

            Template template = TemplateFactory

                    .''loadTemplate''("<nowiki>hello-world.ht</nowiki>ml");

            Map&lt;String, Object&gt; data = '''new''' HashMap&lt;String, Object&gt;();

            <nowiki>data.pu</nowiki>t("message", "Hello world!");

            <nowiki>response.ge</nowiki>tWriter().println(<nowiki>template.ex</nowiki>ecute(data));

        } '''catch''' (TemplateException e) {

            '''throw''' '''new''' ServletException(e);

        }

    }

}

说明：

# <nowiki>TemplateFactory.lo</nowiki>adTemplate(String name) 加载模板并进行解析，默认在类加载目录查找模板文件，可以通过TemplateFactory. initConfig(String basePath,String... configFile) 方法设置模板根目录。
# <nowiki>template.ex</nowiki>ecute(Object dataObj) 将dataObj渲染到模板输出，此处的data为一个Map,实际开发中可以是任何bean, beanObject必需为每个属性定义get方法，因为模板通过get方法来获取数据。
#:# '''定义模板文件'''

新建<nowiki>hello-world.ht</nowiki>ml，在模板中输出 message 属性，代码如下：

&lt;!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "<nowiki>http://www.w3.org/TR/html4/loose.dtd</nowiki>"&gt;

&lt;html&gt;

&lt;head&gt;

&lt;meta http-equiv=''"Content-Type"'' content=''"text/html; charset=UTF-8"''&gt;

&lt;title&gt;Hello world!&lt;/title&gt;

&lt;/head&gt;

&lt;body&gt;

    &lt;font color=''"red"''&gt;&lt;b&gt;${message}&lt;/b&gt;&lt;/font&gt;

&lt;/body&gt;

&lt;/html&gt;

说明：

${message} 表示输出占位标记，这里输出我们在servlet中定义的message属性，执行结果会将${message}替换为”Hello world!”。

::# '''运行'''

将测试项目部署在tomcat中启动，在浏览器地址栏输入[http://localhost:8080/DecotatorTest/HelloWorld.do http://localhost:8080/DecotatorTest/HelloWorld.do] 执行结果如下图：

[[image:]]

通过浏览器查看源文件如下：

&lt;!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "<nowiki>http://www.w3.org/TR/html4/loose.dtd</nowiki>"&gt;

&lt;html&gt;

&lt;head&gt;

&lt;meta http-equiv="Content-Type" content="text/html; charset=UTF-8"&gt;

&lt;title&gt;Hello world!&lt;/title&gt;

&lt;/head&gt;

&lt;body&gt;

    &lt;font color="red"&gt;&lt;b&gt;Hello world!&lt;/b&gt;&lt;/font&gt;

&lt;/body&gt;

&lt;/html&gt;

说明：模板中定义的${message}已经替换为”Hello world!”。

:# '''增加动态块标记'''

在增加动态块标记前先将模板移到WebContent/template目录中（建议将所有模板文件放在同一个目录中，制作模板时所有资源引用都使用template 中的相对路径，这样能让模板见及所得，方便页面制作人员开发），调整后的项目结构如下图：

[[image:]]

下面我们用动态块标记来输出Person对象列表。

::# '''新建Person对象'''

代码如下：

'''package''' <nowiki>com.decotator.test.do</nowiki>main;



/**

 * '''@author''' <nowiki>vencent.lu</nowiki>

 *

 */

'''public''' '''class''' Person {

    

    '''private''' Integer id;

    '''private''' String name;

    '''private''' Byte gender;

    '''private''' Integer age;

    

    /**

     * '''@param''' id

     * '''@param''' name

     * '''@param''' gender

     * '''@param''' age

     */

    '''public''' Person(Integer id, String name, Byte gender, Integer age) {

        '''super'''();

        '''this'''.id = id;

        '''this'''.name = name;

        '''this'''.gender = gender;

        '''this'''.age = age;

    }



    /**

     * '''@return''' the id

     */

    '''public''' Integer getId() {

        '''return''' id;

    }



    /**

     * '''@return''' the name

     */

    '''public''' String getName() {

        '''return''' name;

    }



    /**

     * '''@return''' the gender

     */

    '''public''' Byte getGender() {

        '''return''' gender;

    }



    /**

     * '''@return''' the age

     */

    '''public''' Integer getAge() {

        '''return''' age;

    }    

}

说明：

定义四个属性，并定义相应的get方法，模板读取属性会调用get方法。

::# '''修改Servlet'''

在HelloWorld<nowiki>Servlet.ja</nowiki>va中指定Decorator template 初始化参数，并在doGet方法中创建6个Person实例，并使用HtmlFileTemplate（包含HTML相关处理功能，后续详细说明）渲染输出，HelloWorld<nowiki>Servlet.ja</nowiki>va代码如下：

'''package''' <nowiki>com.decotator.test.se</nowiki>rvlet;



'''import''' <nowiki>java.io</nowiki>.IOException;

'''import''' <nowiki>java.ut</nowiki>il.ArrayList;

'''import''' <nowiki>java.ut</nowiki>il.HashMap;

'''import''' <nowiki>java.ut</nowiki>il.List;

'''import''' <nowiki>java.ut</nowiki>il.Map;



'''import''' <nowiki>javax.se</nowiki>rvlet.ServletConfig;

'''import''' <nowiki>javax.se</nowiki>rvlet.ServletException;

'''import''' <nowiki>javax.servlet.an</nowiki>notation.WebServlet;

'''import''' <nowiki>javax.servlet.ht</nowiki>tp.HttpServlet;

'''import''' <nowiki>javax.servlet.ht</nowiki>tp.HttpServletRequest;

'''import''' <nowiki>javax.servlet.ht</nowiki>tp.HttpServletResponse;



'''import''' <nowiki>com.decotator.test.do</nowiki>main.Person;

'''import''' <nowiki>com.giants.decorator.co</nowiki>re.TemplateFactory;

'''import''' <nowiki>com.giants.decorator.core.ex</nowiki>ception.TemplateException;

'''import''' <nowiki>com.giants.decorator.ht</nowiki>ml.HtmlFileTemplate;



/**

 * Servlet implementation class HelloWorld

 */

@WebServlet("<nowiki>/HelloWorld.do</nowiki>")

'''public''' '''class''' HelloWorld '''extends''' HttpServlet {

    '''private''' '''static''' '''final''' '''long''' ''serialVersionUID'' = 1L;       

   

    /* (non-Javadoc)

     * @see <nowiki>javax.se</nowiki>rvlet.GenericServlet#init(<nowiki>javax.se</nowiki>rvlet.ServletConfig)

     */

    @Override

    '''public''' '''void''' init(ServletConfig config) '''throws''' ServletException {

        '''try''' {

            TemplateFactory.''initConfig''(

                    <nowiki>config.ge</nowiki>tServletContext().getRealPath(""), "template/");

        } '''catch''' (Exception e) {

            '''throw''' '''new''' ServletException(e);

        }

        '''super'''.init(config);

    }



    /**

     * '''@see''' HttpServlet#doGet(HttpServletRequest request, HttpServletResponse response)

     */

    '''protected''' '''void''' doGet(HttpServletRequest request,

            HttpServletResponse response) '''throws''' ServletException, IOException {

        '''try''' {

            Map&lt;String, Object&gt; data = '''new''' HashMap&lt;String, Object&gt;();

            <nowiki>data.pu</nowiki>t("message", "Hello world!");



            List&lt;Person&gt; persons = '''new''' ArrayList&lt;Person&gt;();

            Byte male = 0;

            Byte female = 1;

            <nowiki>persons.ad</nowiki>d('''new''' Person(1, "<nowiki>vencent.lu</nowiki>", male, 32));

            <nowiki>persons.ad</nowiki>d('''new''' Person(2, "Charles", male, 26));

            <nowiki>persons.ad</nowiki>d('''new''' Person(3, "Abigail", female, 23));

            <nowiki>persons.ad</nowiki>d('''new''' Person(4, "James", male, 30));

            <nowiki>persons.ad</nowiki>d('''new''' Person(5, "Arlene", female, 28));

            <nowiki>persons.ad</nowiki>d('''new''' Person(6, "William", male, 29));

            <nowiki>data.pu</nowiki>t("persons", persons);



            <nowiki>response.ge</nowiki>tWriter().println(

                    TemplateFactory.''loadTemplate''(HtmlFileTemplate.'''class''',

                            "<nowiki>hello-world.ht</nowiki>ml").execute(request, data));

        } '''catch''' (TemplateException e) {

            '''throw''' '''new''' ServletException(e);

        }

    }



}

说明：

# <nowiki>TemplateFactory.in</nowiki>itConfig(String basePath, String relativeBasePath, String... configFile)方法对decorator template 进行初始化，上例中指定Decorator操作目录为Webapp所在目录、查找模板的相对目录为 “template/”,则查找模板的绝对路径为”%webapp%/template/”。
# TemplateFactory.loadTemplate(Class&lt;T&gt; templateClass, String name) 方法通过指定templateClass来确定模板渲染的实现类，上例使用HtmlFileTemplate来进行渲染。
#:# '''''''''修改模板'''

修改模板文件<nowiki>hello-world.ht</nowiki>ml，增加图片输出、person对象列表输出，代码如下：

&lt;!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "<nowiki>http://www.w3.org/TR/html4/loose.dtd</nowiki>"&gt;

&lt;html&gt;

&lt;head&gt;

&lt;meta http-equiv=''"Content-Type"'' content=''"text/html; charset=UTF-8"''&gt;

&lt;title&gt;Hello world!&lt;/title&gt;

&lt;/head&gt;

&lt;body&gt;

    &lt;img src=''"images<nowiki>/logo.jp</nowiki>g"''&gt;

    &lt;h1&gt;&lt;font color=''"red"''&gt;&lt;b&gt;${message}&lt;/b&gt;&lt;/font&gt;&lt;/h1&gt;

    &lt;table&gt;

        &lt;tr&gt;

            &lt;th&gt;ID&lt;/th&gt;

            &lt;th&gt;name&lt;/th&gt;

            &lt;th&gt;gender&lt;/th&gt;

            &lt;th&gt;age&lt;/th&gt;

        &lt;/tr&gt;

        &lt;!-- BEGIN forEach : items=persons --&gt;

        &lt;tr&gt;

            &lt;td&gt;${id}&lt;/td&gt;

            &lt;td&gt;${name}&lt;/td&gt;

            &lt;td&gt;${replace(gender,{0:"male",1:"female"})}&lt;/td&gt;

            &lt;td&gt;${age}&lt;/td&gt;

        &lt;/tr&gt;

        &lt;!-- END forEach --&gt;

    &lt;/table&gt;

&lt;/body&gt;

&lt;/html&gt;

说明：

# forEach块实现对集合对象进行遍历输出，通过items参数指定对象名称，上例对persons数组进行遍历输出。
# replace函数将数据替换显示，上例将0显示为”male”、1显示为”female”。
#:# '''运行'''

将测试项目部署在tomcat中启动，在浏览器地址栏输入[http://localhost:8080/DecotatorTest/HelloWorld.do http://localhost:8080/DecotatorTest/HelloWorld.do] 执行结果如下图：

[[image:]]

通过浏览器查看源文件如下：

&lt;!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "<nowiki>http://www.w3.org/TR/html4/loose.dtd</nowiki>"&gt;

&lt;html&gt;

&lt;head&gt;

&lt;meta http-equiv="Content-Type" content="text/html; charset=UTF-8"&gt;

&lt;title&gt;Hello world!&lt;/title&gt;

&lt;/head&gt;

&lt;body&gt;

    &lt;img src="template/images<nowiki>/logo.jp</nowiki>g"&gt;

    &lt;h1&gt;&lt;font color="red"&gt;&lt;b&gt;Hello world!&lt;/b&gt;&lt;/font&gt;&lt;/h1&gt;

    &lt;table&gt;

        &lt;tr&gt;

            &lt;th&gt;ID&lt;/th&gt;

            &lt;th&gt;name&lt;/th&gt;

            &lt;th&gt;gender&lt;/th&gt;

            &lt;th&gt;age&lt;/th&gt;

        &lt;/tr&gt;

        &lt;tr&gt;

            &lt;td&gt;1&lt;/td&gt;

            &lt;td&gt;<nowiki>vencent.lu</nowiki>&lt;/td&gt;

            &lt;td&gt;male&lt;/td&gt;

            &lt;td&gt;32&lt;/td&gt;

        &lt;/tr&gt;

        &lt;tr&gt;

            &lt;td&gt;2&lt;/td&gt;

            &lt;td&gt;Charles&lt;/td&gt;

            &lt;td&gt;male&lt;/td&gt;

            &lt;td&gt;26&lt;/td&gt;

        &lt;/tr&gt;

        &lt;tr&gt;

            &lt;td&gt;3&lt;/td&gt;

            &lt;td&gt;Abigail&lt;/td&gt;

            &lt;td&gt;female&lt;/td&gt;

            &lt;td&gt;23&lt;/td&gt;

        &lt;/tr&gt;

        &lt;tr&gt;

            &lt;td&gt;4&lt;/td&gt;

            &lt;td&gt;James&lt;/td&gt;

            &lt;td&gt;male&lt;/td&gt;

            &lt;td&gt;30&lt;/td&gt;

        &lt;/tr&gt;

        &lt;tr&gt;

            &lt;td&gt;5&lt;/td&gt;

            &lt;td&gt;Arlene&lt;/td&gt;

            &lt;td&gt;female&lt;/td&gt;

            &lt;td&gt;28&lt;/td&gt;

        &lt;/tr&gt;

        &lt;tr&gt;

            &lt;td&gt;6&lt;/td&gt;

            &lt;td&gt;William&lt;/td&gt;

            &lt;td&gt;male&lt;/td&gt;

            &lt;td&gt;29&lt;/td&gt;

        &lt;/tr&gt;

    &lt;/table&gt;

&lt;/body&gt;

&lt;/html&gt;

说明：

# img 标签的src已经被重定向到”template/”目录，HtmlFileTemplate会将所有表态资源的引用重定向到模板文件存放的相对根目录。
# 模板中的forEach块已经按模板定义的格式将persons数组输出。
# gender 已经按replace函数给定的字符串替换。
# '''''''''输出占位标记'''

Decorator Template使用”${}”来标记，{}中间是需要输出的参数、函数。格式如下：

${message}  //输出变量

${<nowiki>person.name</nowiki>}  //输出对象属性

${replace(<nowiki>person.ge</nowiki>nder,{0:"male",1:"female"})} //输出函数执行结果

${6} //输出数值

${"test"} //输出字符串

${6+8}    //输出数字计算结果

<nowiki>${#[3</nowiki>&gt;2]} //输出条件表答式的值

参数与函数的具体使用说明，请参考下文。

# '''参数'''

Decorator Template中的参数只用于输出，作为函数参数、块参数 进行参数传递，参数类型有 变量、全局变量、定值、对象、数组、函数、条件表答式、四则运算，下面对每种类型进行详细说明。

:# '''变量'''

在Servlet或 Controller 向模板转入变量，在模板中输出，或作为模板参数使用，如: ${message}、${<nowiki>person.name</nowiki>} 等。

:# '''全局变量'''

全局变量是一些特殊的模板变量，如 header、request、session、cookie等与servlet context相关的变量，这些变量以”RQ.”开头，详情如下：

# RQ.servletPath：对应HttpServletRequest. getServletPath()。
# RQ.contextPath：对应HttpServletRequest. getContextPath()。
# RQ.header：主要保存一些header信息，目前只保存了Referer,如：RQ.header. referer。
# RQ.request：得到HttpServletRequest中的所有参数，HttpServletRequest. getParameterMap()，目前不支持数组参数。
# RQ.session：得到HttpSession中的所有参数。
# RQ.cookie：得到<nowiki>Cookie[]</nowiki>中的所有参数。
# RQ.currentTemplate：得到当前模板标识（模板名称）。
## '''定值'''

 数值、字符串 都可作为函数参数、块参数 进行参数传递、或在模板上直接输出，如：${6}、${“test”}(字符串必需加引号)、strLimit(<nowiki>news.ti</nowiki>tle,20)。

:# '''对象'''

对象在模板中输入时，会调用<nowiki>Object.to</nowiki>String()方法输出内容，如：${user},会调用<nowiki>user.to</nowiki>String().

对象可以作为参数传递给函数、块参数，也可以调用函数、定义块时通过表答式定义对象，模板中定义对象格式与JSON类似，如：

<nowiki>&lt;!-- BEGIN if: test=#[page.totalPage &gt; 1] --&gt;</nowiki>

        &lt;div class=''"list_page"''&gt; 

            ${paging(

                    'preview-simple-1',

                    strFormat(

                        "film/list-{pageNo}-{categoryCode}-{categoryId}-{regionCode}-{yearId}-{scoreOrUpdateTime}.html?checkType={checkType}",

                        {

                            categoryCode:categoryCode,

                            categoryId:categoryId,

                            regionCode:regionCode,

                            yearId:yearId,

                            scoreOrUpdateTime:scoreOrUpdateTime,

                            checkType:0                        

                        }

                    ),

                    11,page

                )}

          &lt;/div&gt;

        &lt;!-- END if --&gt;

如果定义对象类型为<nowiki>java.ut</nowiki>il.Map,没JSON 的key、value与Map对应，如果为JAVA Bean 没JSON的key、value 与JAVA Bean的属性名称、属性值对应。

:# '''数组'''

模板中的数组对应 <nowiki>java.ut</nowiki>il.List，模板输出是与对象一样，在模板中可以按JSON通用格式定义一个数组。

:# '''函数'''

模板中的函数，实现页面展现相关功能，如 字符串切割、日期格式化、字符串替换 等，模板引擎自带在大量实用的功能函数（下面章节会有详细说明），基本可以满足模板开法的大部份需求，同时可以自定义函数，实现定制的功能。函数配置的如下：

&lt;function name=''"strLimit"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.fu</nowiki>nction.StrLimitFunctionHandler"''&gt;

        &lt;parameter name=''"string"'' type=''"<nowiki>java.la</nowiki>ng.String"'' allowNull=''"false"''/&gt;

        &lt;parameter name=''"threshold"'' type=''"<nowiki>java.la</nowiki>ng.Integer"'' allowNull=''"false"''/&gt;

        &lt;parameter name=''"postfix"'' type=''"<nowiki>java.la</nowiki>ng.String"''/&gt;

    &lt;/function&gt;

    

    &lt;function name=''"strFormat"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.fu</nowiki>nction.StrFormatFunctionHandler"''&gt;

        &lt;parameter name=''"string"'' type=''"<nowiki>java.la</nowiki>ng.String"'' allowNull=''"false"''/&gt;

        &lt;parameter name=''"arguments"'' type=''"<nowiki>java.ut</nowiki>il.Map"'' allowNull=''"false"''/&gt;

    &lt;/function&gt;

:# '''条件表答式'''

条件表答式，用于在模板中进行一些简单的逻辑判断，目前只支持单个条件，不能实现&&、||运算(后续版本会支持)。格式:  <nowiki>#[3</nowiki>&gt;2]

<nowiki>#</nowiki>表示条件表答式开始，中括号中的内容是条件表答式。

:# '''四则运算'''

在模板中可以进行简单的 加、减、乘、除 运算，可以将运算结果作为参数使用，也可以直接在模板中输出，如：${6+8}。

# '''函数'''

模板中的函数，实现页面展现相关功能，如 字符串切割、日期格式化、字符串替换 等，模板引擎自带在大量实用的功能函数，详情如下：

:# '''strLimit(String string, Integer threshold, String postfix)'''

'''功能'''：切割字符串

'''定义'''：

&lt;function name=''"strLimit"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.fu</nowiki>nction.StrLimitFunctionHandler"''&gt;

        &lt;parameter name=''"string"'' type=''"<nowiki>java.la</nowiki>ng.String"'' allowNull=''"false"''/&gt;

        &lt;parameter name=''"threshold"'' type=''"<nowiki>java.la</nowiki>ng.Integer"'' allowNull=''"false"''/&gt;

        &lt;parameter name=''"postfix"'' type=''"<nowiki>java.la</nowiki>ng.String"''/&gt;

    &lt;/function&gt;

'''例子：'''${strlimit(<nowiki>news.ti</nowiki>tle,30,’…’)}

'''说明'''：对字符串切割，对于网页中一行不能完全显示的内容，需要控制每一行显示字数，以免影响页面样式，同时在最后加上后缀，如 … 等。



在配置文件的通过function 来定义模板函数,具体配置说明如下：

# name:指定函数名
# tagHandlerClass:指定处理函数对应的Handler class
# parameter:声明函数的参数

name:参数名

type:参数类型

allowNull:是否允许为NULL

其它函数定义规则完全相同，后续不再说明。

:# '''strFormat(String string, Map arguments)'''

'''功能'''：字符串格式化

'''定义'''：

&lt;function name=''"strFormat"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.fu</nowiki>nction.StrFormatFunctionHandler"''&gt;

        &lt;parameter name=''"string"'' type=''"<nowiki>java.la</nowiki>ng.String"'' allowNull=''"false"''/&gt;

        &lt;parameter name=''"arguments"'' type=''"<nowiki>java.ut</nowiki>il.Map"'' allowNull=''"false"''/&gt;

    &lt;/function&gt;

'''例子：'''

    ${strFormat("detail-{typeId}-{detailId}.html",

                        {

                            typeId:4,

                            detailId:45

                        }

                    )}

'''    '''输出为 <nowiki>detail-4-45.ht</nowiki>ml。

:# '''replace(Object value, Map replaceMap)'''

'''功能'''：字符串替换

'''定义'''：

&lt;function name=''"replace"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.fu</nowiki>nction.ReplaceFunctionHandler"''&gt;

        &lt;parameter name=''"value"'' type=''"<nowiki>java.la</nowiki>ng.Object"'' allowNull=''"false"''/&gt;

        &lt;parameter name=''"replaceMap"'' type=''"<nowiki>java.ut</nowiki>il.Map"'' allowNull=''"false"''/&gt;

    &lt;/function&gt;

'''例子'''：

    ${replace(<nowiki>user.st</nowiki>atus,

{

    0:’正常’,

    1:’冻结’

})}

    如果 <nowiki>user.st</nowiki>atus为0 输出 正常、<nowiki>user.st</nowiki>atus 为 1 输出 冻结，其它值原样输出。

:# '''dateFormat(Date date, String format)'''

'''功能'''：日期时间格式化

'''定义'''：

&lt;function name=''"dateFormat"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.fu</nowiki>nction.DateFormatFunctionHandler"''&gt;

        &lt;parameter name=''"date"'' type=''"<nowiki>java.ut</nowiki>il.Date"'' allowNull=''"false"''/&gt;

        &lt;parameter name=''"format"'' type=''"<nowiki>java.la</nowiki>ng.String"'' allowNull=''"false"''/&gt;

    &lt;/function&gt;

'''例子'''：

    ${dateFormat(date,’ yyyy-MM-dd’)}

:# '''currentDateTime()'''

'''功能'''：得到当前系统时间

'''定义'''：

    &lt;function name=''"currentDateTime"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.fu</nowiki>nction.CurrentDateTimeFunctionHandler"''/&gt;

'''例子'''：

    ${currentDateTime()}

:# '''addDateTime(Date date, String calendarField, Integer increment)'''

'''功能'''：时间运算，返回运算后的时间

'''定义'''：

&lt;function name=''"addDateTime"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.fu</nowiki>nction.AddDateTimeFunctionHandler"''&gt;

        &lt;parameter name=''"date"'' type=''"<nowiki>java.ut</nowiki>il.Date"'' allowNull=''"false"''/&gt;

        &lt;parameter name=''"calendarField"'' type=''"<nowiki>java.la</nowiki>ng.String"'' allowNull=''"false"''/&gt;

        &lt;parameter name=''"increment"'' type=''"<nowiki>java.la</nowiki>ng.Integer"'' allowNull=''"false"''/&gt;

    &lt;/function&gt;

'''例子'''：

    ${addDateTime(date, ‘d’,3)}    日期向后移3天。

'''说明'''：

    此函数对时间日期进行移动，calendarField 指定要移动的日期字段，详情如下：

    y:年、M:月、d:天、E:周、H:小时、m:分钟、s:秒、S:毫秒

:# '''numberFormat(Number num, String format)'''

'''功能'''：数值类型格式化

'''定义'''：

&lt;function name=''"numberFormat"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.fu</nowiki>nction.NumberFormatFunctionHandler"''&gt;

        &lt;parameter name=''"num"'' type=''"<nowiki>java.la</nowiki>ng.Number"'' allowNull=''"false"''/&gt;

        &lt;parameter name=''"format"'' type=''"<nowiki>java.la</nowiki>ng.String"'' allowNull=''"false"''/&gt;

    &lt;/function&gt;

'''例子'''：

    ${numberFormat(565.3456,’0.00’)}  输出 565.34

'''说明'''：

    format定义数字输出的格式，规范如下：

# “0”——表示一位数值;如没有，显示0。如“0000.0000”，整数位&gt;4，按实际输出，&lt;4前面补0，凑足4位。
# “#”——表示任何位数的整数。如没有，则不显示。在小数点模式后使用，只表示一位小数;四舍五入。如：
#:::# <nowiki># </nowiki>无小数，小数部分四舍五入。
#:::# .# 整数部分不变，一位小数，四舍五入。
#:::# .## 整数部分不变，二位小数，四舍五入。
# “.”——表示小数点模式。
# “，”与模式“0”一起使用，表示逗号。
## '''collectionUnion(List arrayList)'''

'''功能'''：合并给定集合

'''定义'''：

&lt;function name=''"collectionUnion"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.fu</nowiki>nction.CollectionUnionFunctionHandler"''&gt;

        &lt;parameter name=''"arrayList"'' type=''"<nowiki>java.ut</nowiki>il.List"'' allowNull=''"false"''/&gt;

    &lt;/function&gt;

'''例子'''：

    collectionUnion(<nowiki>[collection1,collection2,collection3]</nowiki>)

    执行这个函数会把 collection1,collection2,collection3 合并成一个集合返回。

:# '''listUnion(List arrayList)'''

'''功能'''：合并List数组

'''定义'''：

&lt;function name=''"listUnion"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.fu</nowiki>nction.ListUnionFunctionHandler"''&gt;

        &lt;parameter name=''"arrayList"'' type=''"<nowiki>java.ut</nowiki>il.List"'' allowNull=''"false"''/&gt;

    &lt;/function&gt;

'''例子'''：

    <nowiki>listUnion([list1,list2,list3])</nowiki>

    执行这个函数会把 list1,list2,list3 合并成一个数组返回。

:# '''include(String file, String component)'''

'''功能'''：引用一个模板的内容，与jsp中的include类似。

'''定义'''：

&lt;function name=''"include"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.fu</nowiki>nction.IncludeFunctionHandler"''&gt;

        &lt;parameter name=''"file"'' type=''"<nowiki>java.la</nowiki>ng.String"'' allowNull=''"false"''/&gt;

        &lt;parameter name=''"component"'' type=''"<nowiki>java.la</nowiki>ng.String"''/&gt;

    &lt;/function&gt;

'''例子'''：${include("inc<nowiki>/header.ht</nowiki>ml", "body")}

'''说明'''：component 参数指定返回组件类型，为空时返回所有内容，目前主要支持以下两种类型：

# head:返回head部分内容
# body:返回bocy部分内容
## '''getHeadTags(String file, String tag)'''

'''功能'''：返回head 中指定类型TAG。

'''定义'''：

&lt;function name=''"getHeadTags"'' tagHandlerClass=''"<nowiki>com.giants.decorator.ht</nowiki>ml.GetHeadTagsFunctionHandler"''&gt;

        &lt;parameter name=''"file"'' type=''"<nowiki>java.la</nowiki>ng.String"'' allowNull=''"false"''/&gt;

        &lt;parameter name=''"tag"'' type=''"<nowiki>java.la</nowiki>ng.String"''/&gt;

    &lt;/function&gt;

'''例子'''：getHeadTags("inc<nowiki>/header.ht</nowiki>ml","link")

      返回所有link标签。

:# '''url(String url, String filePath)'''

'''功能'''：模板相对URL转全路径URL

'''定义'''：

&lt;function name=''"url"'' tagHandlerClass=''"<nowiki>com.giants.decorator.ht</nowiki>ml.UrlFunctionHandler"''&gt;

        &lt;parameter name=''"url"'' type=''"<nowiki>java.la</nowiki>ng.String"''/&gt;

        &lt;parameter name=''"filePath"'' type=''"<nowiki>java.la</nowiki>ng.String"''/&gt;

    &lt;/function&gt;

'''例子'''：&lt;a href=”${url(‘film<nowiki>/index.ht</nowiki>ml’)}”&gt;电影&lt;/a&gt;

'''说明'''：

开发模板时引用静态资源或URL跳转，都是以模板所在目录为根目录，用户访问页面时，是整个项目的上下文。这个函数的功能就是将模板目录的相对引用和跳转，转化为项目上下文引用关系，这样使模板具有最大的灵活性，项目访问地址发生变化，不会影响到模板的代码，同一个模板可以多处引用，完全兼容。下面以上面例子说明，几种情况下，转化后的URI目录：

# 当前URI <nowiki>index.ht</nowiki>ml 生成代码为 &lt;a href=”film<nowiki>/index.ht</nowiki>ml”&gt;电影&lt;/a&gt;
# 当前URI game<nowiki>/index.ht</nowiki>ml 生成代码为 &lt;a href=”../film<nowiki>/index.ht</nowiki>ml”&gt;电影&lt;/a&gt;
# 当前URI film<nowiki>/list.ht</nowiki>ml 生成代码为 &lt;a href=” <nowiki>index.ht</nowiki>ml”&gt;电影&lt;/a&gt;



filePath指定当前模板的目录，指定这个目录后，会以这个目录重新定们静态资源。

一般情况下不需要使用这个函数，模板解析时会自己为所有资源与URL加上这个函数，只有在某些特殊情况下会用到。

:# '''src(String url)'''

'''功能'''：静态资源引用URL转全路径URL，功能与url(String url, String filePath)类似

'''定义'''：

&lt;function name=''"src"'' tagHandlerClass=''"<nowiki>com.giants.decorator.ht</nowiki>ml.SrcFunctionHandler"''&gt;

        &lt;parameter name=''"url"'' type=''"<nowiki>java.la</nowiki>ng.String"'' allowNull=''"false"''/&gt;

    &lt;/function&gt;

'''例子'''：&lt;img src="${src(‘images<nowiki>/none.jp</nowiki>g’)} " /&gt;

:# ''''''paging(String pagingWidget, String pageActionUrl, Integer pageNumCount, Page page)'''

'''功能'''：生成分页代码

'''定义'''：

&lt;function name=''"paging"'' tagHandlerClass=''"<nowiki>com.giants.decorator.ht</nowiki>ml.PagingFunctionHandler"''&gt;

        &lt;parameter name=''"pagingWidget"'' type=''"<nowiki>java.la</nowiki>ng.String"'' allowNull=''"false"''/&gt;

        &lt;parameter name=''"pageActionUrl"'' type=''"<nowiki>java.la</nowiki>ng.String"'' allowNull=''"false"''/&gt;

        &lt;parameter name=''"pageNumCount"'' type=''"<nowiki>java.la</nowiki>ng.Integer"''/&gt;

        &lt;parameter name=''"page"'' type=''"<nowiki>com.giants.common.to</nowiki>ols.Page"''/&gt;

    &lt;/function&gt;

'''例子'''：

        ${paging(

                    'preview-simple-1',

                    'film/list-{pageNo}.html',

                    11,page

                )}

'''参数说明'''：

# pagingWidget:分页组件名称目前一共有6种效果，具体如下：
# preview

[[image:Picture 3|584x28px|C:\Users\lutao\AppData\Roaming\Tencent\Users\61430709\QQ\WinTemp\RichOle\%X~](]`T)_U3TL8KI$IDFIF.jpg]]

# preview-full

[[image:Picture 5|584px|C:\Users\lutao\AppData\Roaming\Tencent\Users\61430709\QQ\WinTemp\RichOle\[%6GV@149MT}9HSO0AX6)V6.jpg]]

# preview-simple

[[image:Picture 7|C:\Users\lutao\AppData\Roaming\Tencent\Users\61430709\QQ\WinTemp\RichOle\(N(86A16MM6{AH0KL4((6_6.jpg]]

# preview-simple-1

[[image:Picture 1|C:\Users\lutao\AppData\Roaming\Tencent\Users\61430709\QQ\WinTemp\RichOle\YI6BO$7)IF7P_HI8J[AYKK9.jpg]]

# preview-simple-2

[[image:Picture 9|C:\Users\lutao\AppData\Roaming\Tencent\Users\61430709\QQ\WinTemp\RichOle\`{R)P)[}}5BC%RH@I}L6``8.jpg]]

# preview-simple-3

[[image:Picture 11|C:\Users\lutao\AppData\Roaming\Tencent\Users\61430709\QQ\WinTemp\RichOle\2V~(IY}SN6BB](1KP9U6)5I.jpg]]

# pageActionUrl:处理页面URL地址
# pageNumCount:显示页码数量
# page:分页page对象，由后台传入模板
## ''''''getWidgetCode(String widgetName, String type)'''

'''功能'''：获取组件指定类型的代码

'''定义'''：

&lt;function name=''"getWidgetCode"'' tagHandlerClass=''"<nowiki>com.giants.decorator.ht</nowiki>ml.GetWidgetCodeFunctionHandler"''&gt;

        &lt;parameter name=''"widgetName"'' type=''"<nowiki>java.la</nowiki>ng.String"'' allowNull=''"false"''/&gt;

        &lt;parameter name=''"type"'' type=''"<nowiki>java.la</nowiki>ng.String"'' allowNull=''"false"''/&gt;

    &lt;/function&gt;

'''例子'''：${getWidgetCode('preview','style-body')}

'''参数说明'''：

# widgetName:组件名称
# type:获取代码类型，与head 中标签类型相对应 title、meta、style、script、link 等，别外还有两个比较特殊的类型如下：
# style-body:只返回style样式内容，不包含开始和结束标记。
# script-body:只返回script 脚本内容，不包含开始和结束标记。
## '''size(Object value)'''

'''功能'''：得到集合的大小，如果是非集合则返回 1

'''定义'''：

&lt;function name=''"size"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.fu</nowiki>nction.SizeFunctionHandler"''&gt;

        &lt;parameter name=''"value"'' type=''"<nowiki>java.la</nowiki>ng.Object"'' allowNull=''"false"''/&gt;

    &lt;/function&gt;

'''例子'''：${size(collections)}

:# '''urlEncoder(String str, String enc)'''

'''功能'''：对URL进行Encoder编码

'''定义'''：

&lt;function name=''"urlEncoder"'' tagHandlerClass=''"<nowiki>com.giants.decorator.ht</nowiki>ml.UrlEncoderFunctionHandler"''&gt;

        &lt;parameter name=''"str"'' type=''"<nowiki>java.la</nowiki>ng.String"'' allowNull=''"false"''/&gt;

        &lt;parameter name=''"enc"'' type=''"<nowiki>java.la</nowiki>ng.String"''/&gt;

    &lt;/function&gt;

'''例子'''：${urlEncoder(‘<nowiki>search-1.ht</nowiki>ml?filmName=网上鬼妻’,’UTF-8’)}

      enc 默认编码方式为UTF-8

:# ''''''jsonObject(Object object)'''

'''功能'''：将JAVA对象转成Json对象

'''定义'''：

&lt;function name=''"jsonObject"'' tagHandlerClass=''"<nowiki>com.giants.decorator.ht</nowiki>ml.JsonObjectFunctionHandler"''&gt;

        &lt;parameter name=''"object"'' type=''"<nowiki>java.la</nowiki>ng.Object"'' allowNull=''"false"''/&gt;

    &lt;/function&gt;

'''例子'''：${jsonObject(user)}

:# '''getArrayElement(Object value, Integer index)'''

'''功能'''：得到数组中的一个元素

'''定义'''：

    &lt;function name=''"getArrayElement"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.fu</nowiki>nction.GetArrayElementFunctionHandler"''&gt;

        &lt;parameter name=''"value"'' type=''"<nowiki>java.la</nowiki>ng.Object"'' allowNull=''"false"''/&gt;

        &lt;parameter name=''"index"'' type=''"<nowiki>java.la</nowiki>ng.Integer"'' allowNull=''"false"''/&gt;

    &lt;/function&gt;

'''例子'''：${getArrayElement(list,5)}   index是元素对应索引值 这里表示list的第6个元素。

:# '''toString(Object object)'''

'''功能'''：调用对象的toString方法输出对象内容

'''定义'''：

&lt;function name=''"toString"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.fu</nowiki>nction.ToStringFunctionHandler"''&gt;

        &lt;parameter name=''"object"'' type=''"<nowiki>java.la</nowiki>ng.Object"'' allowNull=''"false"''/&gt;

    &lt;/function&gt;

'''例子'''：${toString(user)}

:# '''自定义函数'''

自带的函数可以解决模板开发中的大部分问题，但很多时候还是需要自己定义一些函数，实现一些定制化的需求，Decorator提供了自定义函数的接口与配置，下面以一个例子详细说明，我们需要实现一个取得系统模块菜单的函数，步骤如下：

::# ''''''实现函数处理Handler Class'''

函数处理类只需要实现 <nowiki>com.giants.decorator.core.fu</nowiki>nction.FunctionHandler 接口，并实现接口的 execute 方法，代码如下：

'''package''' <nowiki>com.sicent.net008client.web.decorator.fu</nowiki>nction;



'''import''' <nowiki>java.net</nowiki>.URLDecoder;

'''import''' <nowiki>java.ut</nowiki>il.ArrayList;

'''import''' <nowiki>java.ut</nowiki>il.List;

'''import''' <nowiki>java.ut</nowiki>il.Map;



'''import''' <nowiki>org.apache.commons.la</nowiki>ng.StringUtils;



'''import''' <nowiki>com.giants.decorator.co</nowiki>re.Parameter;

'''import''' <nowiki>com.giants.decorator.core.ex</nowiki>ception.TemplateException;

'''import''' <nowiki>com.giants.decorator.core.fu</nowiki>nction.FunctionHandler;

'''import''' <nowiki>com.sicent.net008client.com</nowiki>mon.Net008ClientHelper;

'''import''' <nowiki>com.sicent.net008client.version.co</nowiki>ntrol.InternetBar;

'''import''' <nowiki>com.sicent.net008client.version.co</nowiki>ntrol.Module;

'''import''' <nowiki>com.sicent.net008client.version.co</nowiki>ntrol.VersionWrapper;

'''import''' <nowiki>com.sicent.net008client.version.se</nowiki>rvice.VersionService;



'''public''' '''class''' GetModuleConfigFunctionHandler '''implements''' FunctionHandler {



    @Override

    '''public''' Object execute(Map&lt;String, Object&gt; globalVarMap, Object dataObj,

            List&lt;Parameter&gt; parameters) '''throws''' TemplateException {

        '''try''' {

            String snbid = (String) <nowiki>parameters.ge</nowiki>t(0).parse(globalVarMap,dataObj);

            String vendorType = (String) <nowiki>parameters.ge</nowiki>t(1).parse(globalVarMap,dataObj);

            '''if''' (StringUtils.''isEmpty''(snbid) || StringUtils.''isEmpty''(vendorType)) {

                '''return''' '''new''' ArrayList&lt;Module&gt;();

            }

            VersionService versionService = (VersionService) Net008ClientHelper.''getSpringBean''("versionService");

            snbid = URLDecoder.''decode''(snbid, "UTF-8");

            InternetBar internetBar = <nowiki>versionService.fi</nowiki>ndInternetBar(snbid, vendorType);

            VersionWrapper versionWrapper = <nowiki>versionService.fi</nowiki>ndVersion(internetBar);

            '''return''' <nowiki>versionWrapper.ge</nowiki>tModules();

        } '''catch''' (Exception e) {

            '''return''' '''new''' ArrayList&lt;Module&gt;(); 

        }

    }

}

::# '''增加自定义函数配置'''

在<nowiki>decorator-template.xm</nowiki>l 中增加 getModuleConfigFunction 的配置，配置详情如下：

&lt;function name=''"getModuleConfig"'' tagHandlerClass=''"<nowiki>com.sicent.net008client.web.decorator.fu</nowiki>nction.GetModuleConfigFunctionHandler"''&gt;

        &lt;parameter name=''"snbid"'' type=''"<nowiki>java.la</nowiki>ng.String"''/&gt;

        &lt;parameter name=''"vendorType"'' type=''"<nowiki>java.la</nowiki>ng.String"''/&gt;

    &lt;/function&gt;

现在已经可以在模板中使用 getModuleConfig 函数，模板中调用函数生成菜单代码如下：

&lt;ul class=''"tabs"'' id=''"header_topnav"'' data-path=''"${<nowiki>RQ.cu</nowiki>rrentTemplate}"''&gt;        

          &lt;!-- BEGIN forEach : items=getModuleConfig(<nowiki>RQ.cookie.sn</nowiki>bid, <nowiki>RQ.cookie.ba</nowiki>rVendorType) var="nav" --&gt;

          &lt;li&gt;&lt;a href=''"${url(<nowiki>nav.ac</nowiki>cessUri)}?t=__TIME__"'' class=''"header_go_url"'' data-statistic=''"${url(strFormat('statistic<nowiki>/moduleClick.ht</nowiki>ml?moduleCode={moduleCode}&moduleName={moduleName}', {moduleCode: <nowiki>nav.mo</nowiki>duleCode, moduleName: <nowiki>nav.mo</nowiki>duleName}))}"''&gt;&lt;span&gt;${<nowiki>nav.mo</nowiki>duleName}&lt;/span&gt;&lt;/a&gt;&lt;em&gt;&lt;/em&gt;&lt;/li&gt;

          &lt;!-- END forEach --&gt;

        &lt;/ul&gt;

大家会看到代码中 有两行注解&lt;!--… --&gt;的部分，是我们的动态块，接下的章节我们详细介绍。

# '''动态块标记'''

网页中时常会根据一些条件来决定，是否要显示某块内容，或遍历一个集合重复展示某块内容，我们把这些内容称为 Block（动态块）Decorator实现在大部份常用的 Block,同进可以根据自己项目的需要自定义 Block, 动态块的使用详情如下：

:# '''tag'''

'''功能'''：标记一个块，没有逻辑功能

'''定义'''：

    &lt;block name=''"tag"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.bl</nowiki>ock.TagBlockHandler"''/&gt;

'''例子'''：

&lt;!-- BEGIN tag : var='tagVar' --&gt;

    &lt;table&gt;

        &lt;tr&gt;

            &lt;th&gt;id:&lt;/th&gt;

            &lt;td&gt;${<nowiki>tagVar.person.id</nowiki>}&lt;/td&gt;

        &lt;/tr&gt;

        &lt;tr&gt;

            &lt;th&gt;name:&lt;/th&gt;

            &lt;td&gt;${<nowiki>tagVar.person.name</nowiki>}&lt;/td&gt;

        &lt;/tr&gt;

        &lt;tr&gt;

            &lt;th&gt;gender:&lt;/th&gt;

            &lt;td&gt;${replace(<nowiki>tagVar.person.ge</nowiki>nder,{0:"male",1:"female"})}&lt;/td&gt;

        &lt;/tr&gt;

        &lt;tr&gt;

            &lt;th&gt;age:&lt;/th&gt;

            &lt;td&gt;${<nowiki>tagVar.person.ag</nowiki>e}&lt;/td&gt;

        &lt;/tr&gt;

    &lt;/table&gt;

    &lt;!-- END tag --&gt;

'''说明'''：

    块定义与函数定义类型，只是关键字不一样，具体各参数配置含义参考函数定义说明。

Tag 是最基本的块标记，没有任何逻辑实现，var参数是所有动态块都具有的一个参数，将动态块接受的数据对象取别名，这样就可以在块使用这个别名来引用。

    后椟动态块定义中将不会出现 var 参数，但所有的动态块都可以使用 var 参数。

:# '''object'''

'''功能'''：引用一个对象实例到块中

'''定义'''：

&lt;block name=''"object"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.bl</nowiki>ock.ObjectBlockHandler"''&gt;

        &lt;parameter name=''"value"'' type=''"<nowiki>java.la</nowiki>ng.Object"''/&gt;

    &lt;/block&gt;

'''例子'''：

&lt;!-- BEGIN object : value=person --&gt;

    &lt;table&gt;

        &lt;tr&gt;

            &lt;th&gt;id:&lt;/th&gt;

            &lt;td&gt;${id}&lt;/td&gt;

        &lt;/tr&gt;

        &lt;tr&gt;

            &lt;th&gt;name:&lt;/th&gt;

            &lt;td&gt;${name}&lt;/td&gt;

        &lt;/tr&gt;

        &lt;tr&gt;

            &lt;th&gt;gender:&lt;/th&gt;

            &lt;td&gt;${replace(gender,{0:"male",1:"female"})}&lt;/td&gt;

        &lt;/tr&gt;

        &lt;tr&gt;

            &lt;th&gt;age:&lt;/th&gt;

            &lt;td&gt;${age}&lt;/td&gt;

        &lt;/tr&gt;

    &lt;/table&gt;

    &lt;!-- END object --&gt;

'''说明'''：

    通过value参数引用一个对象，在块中直接用这个对象的属性引用输出，如上例，不用重复输入person。

:# '''forEach'''

'''功能'''：遍历一个集合，按块中代码循环输出

'''定义'''：

&lt;block name=''"forEach"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.bl</nowiki>ock.ForEachBlock"''&gt;

        &lt;parameter name=''"items"'' type=''"<nowiki>java.la</nowiki>ng.Object"''/&gt;

        &lt;parameter name=''"varStatus"'' type=''"<nowiki>java.la</nowiki>ng.String"''/&gt;

    &lt;/block&gt;

'''例子'''：

&lt;table&gt;

        &lt;tr&gt;

            &lt;th&gt;id&lt;/th&gt;

            &lt;th&gt;name&lt;/th&gt;

            &lt;th&gt;gender&lt;/th&gt;

            &lt;th&gt;age&lt;/th&gt;

        &lt;/tr&gt;

        &lt;!-- BEGIN forEach : items=personList --&gt;

        &lt;tr&gt;

            &lt;td&gt;${id}&lt;/td&gt;

            &lt;td&gt;${name}&lt;/td&gt;

            &lt;td&gt;${replace(gender,{0:"male",1:"female"})}&lt;/td&gt;

            &lt;td&gt;${age}&lt;/td&gt;

        &lt;/tr&gt;

        &lt;!-- END forEach --&gt;

    &lt;/table&gt;

'''说明'''：

    将集合中的每个元素依次取出，并按块中代码循环输出，如果想得到每行索引值，进行相应控制，可以使用 varStatus 定义status对象，可以取得以下几个值：

# index:每行索引值
# count:集合大小
# first:是否第一个元素
# last:是否最后一个元素
## '''forNum'''

'''功能'''：根据转入的数值区间循环

'''定义'''：

&lt;block name=''"forNum"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.bl</nowiki>ock.ForNumBlock"''&gt;

        &lt;parameter name=''"start"'' type=''"<nowiki>java.la</nowiki>ng.Long"'' allowNull=''"false"''/&gt;

        &lt;parameter name=''"end"'' type=''"<nowiki>java.la</nowiki>ng.Long"'' allowNull=''"false"''/&gt;

    &lt;/block&gt;

'''例子'''：

&lt;table&gt;

        &lt;tr&gt;

            &lt;th&gt;id&lt;/th&gt;

            &lt;th&gt;name&lt;/th&gt;

            &lt;th&gt;gender&lt;/th&gt;

            &lt;th&gt;age&lt;/th&gt;

        &lt;/tr&gt;

        &lt;!-- BEGIN forNum : start=0 end=2 var='num' --&gt;

            &lt;!-- BEGIN object : value=getArrayElement(personList,num) --&gt;

            &lt;tr&gt;

                &lt;td&gt;${id}&lt;/td&gt;

                &lt;td&gt;${name}&lt;/td&gt;

                &lt;td&gt;${replace(gender,{0:"male",1:"female"})}&lt;/td&gt;

                &lt;td&gt;${age}&lt;/td&gt;

            &lt;/tr&gt;

            &lt;!-- END object --&gt;

        &lt;!-- END forNum --&gt;

    &lt;/table&gt;

:# '''if'''

'''功能'''：当条件成立时输出动态块内容

'''定义'''：

&lt;block name=''"if"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.bl</nowiki>ock.ConditionBlockHandler"''&gt;

        &lt;parameter name=''"test"'' type=''"<nowiki>java.la</nowiki>ng.Boolean"'' allowNull=''"false"''/&gt;

    &lt;/block&gt;

'''例子'''：

<nowiki>&lt;!-- BEGIN if : test=#[person not empty] --&gt;</nowiki>

    &lt;table&gt;

        &lt;tr&gt;

            &lt;th&gt;id:&lt;/th&gt;

            &lt;td&gt;${<nowiki>person.id</nowiki>}&lt;/td&gt;

        &lt;/tr&gt;

        &lt;tr&gt;

            &lt;th&gt;name:&lt;/th&gt;

            &lt;td&gt;${<nowiki>person.name</nowiki>}&lt;/td&gt;

        &lt;/tr&gt;

        &lt;tr&gt;

            &lt;th&gt;gender:&lt;/th&gt;

            &lt;td&gt;${replace(<nowiki>person.ge</nowiki>nder,{0:"male",1:"female"})}&lt;/td&gt;

        &lt;/tr&gt;

        &lt;tr&gt;

            &lt;th&gt;age:&lt;/th&gt;

            &lt;td&gt;${<nowiki>person.ag</nowiki>e}&lt;/td&gt;

        &lt;/tr&gt;

    &lt;/table&gt;

    &lt;!-- END if --&gt;

'''说明'''：

    test 参数为布尔值，可以直接使用后台转入的boolean类型，也可以是模板传的的boolean表答式，格式必需为<nowiki> #[</nowiki>布尔表答式]。支持运算符如下：

<nowiki>= , == , &gt; , &lt; , &gt;= , &lt;= , != , is empty , not empty , is null , not null</nowiki>

:# '''when'''

'''功能'''：实现功能与if完全一样，一般作为choose的子块使用

'''定义'''：

&lt;block name=''"when"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.bl</nowiki>ock.ConditionBlockHandler"''&gt;

        &lt;parameter name=''"test"'' type=''"<nowiki>java.la</nowiki>ng.Boolean"'' allowNull=''"false"''/&gt;

    &lt;/block&gt;

'''例子'''：

&lt;!-- BEGIN when<nowiki> : test=#[person not empty] --&gt;</nowiki>

    &lt;table&gt;

        &lt;tr&gt;

            &lt;th&gt;id:&lt;/th&gt;

            &lt;td&gt;${<nowiki>person.id</nowiki>}&lt;/td&gt;

        &lt;/tr&gt;

        &lt;tr&gt;

            &lt;th&gt;name:&lt;/th&gt;

            &lt;td&gt;${<nowiki>person.name</nowiki>}&lt;/td&gt;

        &lt;/tr&gt;

        &lt;tr&gt;

            &lt;th&gt;gender:&lt;/th&gt;

            &lt;td&gt;${replace(<nowiki>person.ge</nowiki>nder,{0:"male",1:"female"})}&lt;/td&gt;

        &lt;/tr&gt;

        &lt;tr&gt;

            &lt;th&gt;age:&lt;/th&gt;

            &lt;td&gt;${<nowiki>person.ag</nowiki>e}&lt;/td&gt;

        &lt;/tr&gt;

    &lt;/table&gt;

    &lt;!-- END when --&gt;

:# '''otherwise'''

'''功能'''：作为choose的子块使用，当所有when条件都不满足时，输出otherwise块内容

'''定义'''：

    &lt;block name=''"otherwise"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.bl</nowiki>ock.TagBlockHandler"''/&gt;

'''例子'''：请参考choose块说明

:# '''choose'''

'''功能'''：实现分支选择功能

'''定义'''：

&lt;block name=''"choose"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.bl</nowiki>ock.ChooseBlock"''&gt;

        &lt;blockStructure name=''"whens"'' blockName=''"when"'' multiton=''"true"'' required=''"true"''/&gt;

        &lt;blockStructure name=''"otherwise"'' blockName=''"otherwise"''/&gt;

    &lt;/block&gt;

'''例子'''：

&lt;!-- BEGIN forEach : items=personList --&gt;

        &lt;tr&gt;

            &lt;td&gt;${id}&lt;/td&gt;

            &lt;td&gt;${name}&lt;/td&gt;

            &lt;td&gt;${replace(gender,{0:"male",1:"female"})}&lt;/td&gt;

            &lt;td&gt;${age}&lt;/td&gt;

            &lt;!-- BEGIN choose --&gt;

                <nowiki>&lt;!-- BEGIN when : test=#[gender==0] --&gt;</nowiki>

                    &lt;td&gt;帅哥&lt;/td&gt;

                &lt;!-- END when --&gt;

                <nowiki>&lt;!-- BEGIN when : test=#[gender==1] --&gt;</nowiki>

                    &lt;td&gt;美女&lt;/td&gt;

                &lt;!-- END when --&gt;

                &lt;!-- BEGIN otherwise --&gt;

                    &lt;td&gt;未知&lt;/td&gt;

                &lt;!-- END otherwise --&gt;

            &lt;!-- END choose --&gt;

        &lt;/tr&gt;

        &lt;!-- END forEach --&gt;

'''说明'''：

    choose实现多个条件分支输出，当所有when的条件都不满足时输出otherwise块中的内容。

:# '''paging'''

'''功能'''：根据当前分页对象输出分页块

'''定义'''：

&lt;block name=''"paging"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.bl</nowiki>ock.PagingBlock"''&gt;

        &lt;parameter name=''"value"'' type=''"<nowiki>com.giants.common.to</nowiki>ols.Page"''/&gt;

        &lt;parameter name=''"pageActionUrl"'' type=''"<nowiki>java.la</nowiki>ng.String"''/&gt;

        &lt;parameter name=''"pageNumCount"'' type=''"<nowiki>java.la</nowiki>ng.Integer"''/&gt;

    &lt;/block&gt;

'''例子'''：

&lt;!-- BEGIN paging : value=page pageActionUrl='film/list-{pageNo}.html' pageNumCount=pageNumCount --&gt;

    &lt;div style="clear: ''both''; height: ''0px''"&gt;&lt;/div&gt;

    &lt;div class=''"decotator_paging"''&gt;

        &lt;div class=''"info"''&gt;

            第${pageNo}页&nbsp;&nbsp;共${totalPage}页&nbsp;&nbsp;共${total}条&nbsp;&nbsp;每页${pageSize}条

        &lt;/div&gt;

        &lt;div class=''"navigation"''&gt;

            <nowiki>&lt;!-- BEGIN if : test=#[pageNo &gt; 1] --&gt;</nowiki>

            &lt;a href=''"${url(strFormat(actionUrl,{pageNo:1}))}"''&gt;首页&lt;/a&gt; &lt;a

                href=''"${url(strFormat(actionUrl,{pageNo:pageNo-1}))}"''

                class=''"prev"''&gt;&lt;b&gt;&lt;/b&gt;上一页&lt;/a&gt;

            &lt;!-- END if --&gt;

            &lt;!-- BEGIN forEach : items=pageNumbers var="pn" --&gt;

            &lt;!-- BEGIN choose --&gt;

            &lt;!-- BEGIN when : test=<nowiki>pn.el</nowiki>lipsis --&gt;

            &lt;span&gt;...&lt;/span&gt;

            &lt;!-- END when --&gt;

            <nowiki>&lt;!-- BEGIN when : test=#[pn.pageNo != pageNo] --&gt;</nowiki>

            &lt;a

                href=''"${url(strFormat(actionUrl,{pageNo:<nowiki>pn.pa</nowiki>geNo}))}"''&gt;${<nowiki>pn.pa</nowiki>geNo}&lt;/a&gt;

            &lt;!-- END when --&gt;

            &lt;!-- BEGIN otherwise --&gt;

            &lt;a class=''"selected"''&gt;${<nowiki>pn.pa</nowiki>geNo}&lt;/a&gt;

            &lt;!-- END otherwise --&gt;

            &lt;!-- END choose --&gt;

            &lt;!-- END forEach --&gt;

            <nowiki>&lt;!-- BEGIN if : test=#[pageNo &lt; totalPage] --&gt;</nowiki>

            &lt;a

                href=''"${url(strFormat(actionUrl,{pageNo:pageNo+1}))}"''

                class=''"next"''&gt;&lt;b&gt;&lt;/b&gt;下一页&lt;/a&gt; &lt;a

                href=''"${url(strFormat(actionUrl,{pageNo:totalPage}))}"''&gt;末页&lt;/a&gt;

            &lt;!-- END if --&gt;

            &nbsp;跳转至 &lt;input type=''"text"'' id=''"${pagingKey}_jumpPageNo"''

                class=''"text"''

                onkeyup="decotator_paging_inputPageNo(this,<nowiki>document.ge</nowiki>tElementById('${pagingKey}_jumpPageButton'))"&gt;

            页 &lt;input id=''"${pagingKey}_jumpPageButton"'' class=''"button"'' value=''"确定"''

                type=''"button"'' disabled

                onclick="decotator_paging_JumpPageNo('${url(actionUrl)}',<nowiki>document.ge</nowiki>tElementById('${pagingKey}_jumpPageNo'))"&gt;

        &lt;/div&gt;

    &lt;/div&gt;

    &lt;div style="clear: ''both''; height: ''0px''"&gt;&lt;/div&gt;

    &lt;!-- END paging --&gt;

'''说明'''：

# paging块接收 page 对象，并对page中的页码进行遍历，得到相应页码，交对跳转URL进行组装。
# paging块一般很少在模板中使用，我们直接使用paging函数就能很方便的输出分页信息。实际上 paging函数从paging块封装而成的。（请参考6.14）
## '''自定义动态块'''

自带的动态块可以解决模板开发中的大部分问题，但很多时候还是需要自己定义一些动态块，实现一些定制化的需求，Decorator提供了自定义动态块的接口与配置，步骤如下：

::# ''''''实现动态块处理Handler Class'''

动态块处理类只需要实现 <nowiki>com.giants.decorator.core.bl</nowiki>ock.BlockHandler 接口，并实现parseOperateObject()方法，代码如下：

'''package''' <nowiki>com.giants.decorator.core.bl</nowiki>ock;

'''import''' <nowiki>java.ut</nowiki>il.Map;

'''import''' <nowiki>com.giants.decorator.co</nowiki>re.Parameter;

'''import''' <nowiki>com.giants.decorator.core.ex</nowiki>ception.TemplateException;



/**

 * '''@author''' <nowiki>vencent.lu</nowiki>

 *

 */

'''public''' '''class''' ObjectBlockHandler '''implements''' BlockHandler {



    /* (non-Javadoc)

     * @see <nowiki>com.giants.decorator.core.bl</nowiki>ock.BlockHandler#parseOperateObject(<nowiki>java.ut</nowiki>il.Map, <nowiki>java.la</nowiki>ng.Object, <nowiki>java.ut</nowiki>il.Map)

     */

    @Override

    '''public''' Object parseOperateObject(Map&lt;String, Object&gt; globalVarMap,

            Object dataObj, Map&lt;String, Parameter&gt; parameterMap)

            '''throws''' TemplateException {

        '''if''' (parameterMap == '''null''' || <nowiki>parameterMap.ge</nowiki>t("value") == '''null''') {

            '''return''' '''null''';

        }

        '''return''' <nowiki>parameterMap.ge</nowiki>t("value").parse(globalVarMap, dataObj);

    }

}

这是object动态块的代码，只是取得value参数转入的对象，也可以在parseOperateObject() 方法中做一些复杂的业务处理。



::# '''增加自定义块配置'''

在<nowiki>decorator-template.xm</nowiki>l中配置新增的block配置，详情如下：

&lt;block name=''"object"'' tagHandlerClass=''"<nowiki>com.giants.decorator.core.bl</nowiki>ock.ObjectBlockHandler"''&gt;

        &lt;parameter name=''"value"'' type=''"<nowiki>java.la</nowiki>ng.Object"''/&gt;

    &lt;/block&gt;

# '''''''''组件'''

将一个模板的内容封装成一个组件（widget），可以在函数和程序中直接使用组件来渲染页面。通过这种方式，可以把一些功能模块效果，封装成可重用的组件，在其它地方重复使用，减少模板中的重复代码，如paging函数就是直接使用组件渲染页面，并可以在参数中指定不同的效果(详情见 6.14)。目前Decorator内置了分页相关的组件，组件定义如下：

&lt;widget name=''"preview-full"'' widgetFile=''"classpath:com/giants/decorator/html/widget/paging<nowiki>/preview-full.ht</nowiki>ml"''/&gt;

    &lt;widget name=''"preview"'' widgetFile=''"classpath:com/giants/decorator/html/widget/paging<nowiki>/preview.ht</nowiki>ml"''/&gt;

    &lt;widget name=''"preview-simple"'' widgetFile=''"classpath:com/giants/decorator/html/widget/paging<nowiki>/preview-simple.ht</nowiki>ml"''/&gt;

    &lt;widget name=''"preview-simple-1"'' widgetFile=''"classpath:com/giants/decorator/html/widget/paging<nowiki>/preview-simple-1.ht</nowiki>ml"''/&gt;

    &lt;widget name=''"preview-simple-2"'' widgetFile=''"classpath:com/giants/decorator/html/widget/paging<nowiki>/preview-simple-2.ht</nowiki>ml"''/&gt;

    &lt;widget name=''"preview-simple-3"'' widgetFile=''"classpath:com/giants/decorator/html/widget/paging<nowiki>/preview-simple-3.ht</nowiki>ml"''/&gt;

每个组件代码与效果如下：

:# '''preview'''

[[image:Picture 3|661x28px|C:\Users\lutao\AppData\Roaming\Tencent\Users\61430709\QQ\WinTemp\RichOle\%X~](]`T)_U3TL8KI$IDFIF.jpg]]

:# '''preview-full'''

[[image:Picture 5|664x24px|C:\Users\lutao\AppData\Roaming\Tencent\Users\61430709\QQ\WinTemp\RichOle\[%6GV@149MT}9HSO0AX6)V6.jpg]]

:# '''preview-simple'''

[[image:Picture 7|554x29px|C:\Users\lutao\AppData\Roaming\Tencent\Users\61430709\QQ\WinTemp\RichOle\(N(86A16MM6{AH0KL4((6_6.jpg]]

:# '''''''''preview-simple-1'''

[[image:Picture 1|C:\Users\lutao\AppData\Roaming\Tencent\Users\61430709\QQ\WinTemp\RichOle\YI6BO$7)IF7P_HI8J[AYKK9.jpg]]

:# '''preview-simple-2'''

[[image:Picture 9|C:\Users\lutao\AppData\Roaming\Tencent\Users\61430709\QQ\WinTemp\RichOle\`{R)P)[}}5BC%RH@I}L6``8.jpg]]

:# '''preview-simple-3'''

[[image:Picture 11|C:\Users\lutao\AppData\Roaming\Tencent\Users\61430709\QQ\WinTemp\RichOle\2V~(IY}SN6BB](1KP9U6)5I.jpg]]

:# '''自定义组件'''

自定义组件只需要制作相应交易的模板，并增加相应组件配置，及可以函数和代码中引用，具体步骤如下：

::# '''组件定义'''

在<nowiki>decorator-template.xm</nowiki>l中配置新增的widget配置，详情如下：

&lt;widget name=''"example"'' widgetFile=''"widget/example.html"''/&gt;

widgetFile为template文件夹中的相对地址。

::# '''组件使用'''

在函数和代码中均可以直接使用widget，使用如下代码及可得到这个组件模板对象

<nowiki>TemplateFactory.lo</nowiki>adWidgetTemplate(‘example’)

# '''子域名配置'''

一些大型网站，会同时使用多个域名，如 图片、js引用、样式表引用 需要使用不同的二级域名，这样网页加载速度更快，上CDN后也会更加方便。在Decorator 中所有的资源引用框架自己会重新计算路径，因此也可以在不同资源的前面加上不同域名。只需要在<nowiki>decorator-template.xm</nowiki>l增加相应配置及可实现，如下：

&lt;urlDomainName whetherAddDomainName=''"true"'' rules=''".*\.(jpg|gif|png|css|js)"''&gt;

        &lt;urlDomainNameRules rules=''".*\.(jpg|gif|png)"''&gt;

            &lt;domainName value=''"<nowiki>img.demo.net</nowiki>"''/&gt;

        &lt;/urlDomainNameRules&gt;

        &lt;urlDomainNameRules rules=''".*\.(css|js)"''&gt;

            &lt;domainName value=''"<nowiki>csf.demo.net</nowiki>"''/&gt;

        &lt;/urlDomainNameRules&gt;

    &lt;/urlDomainName&gt;

# whetherAddDomainName 设置是否添加域名，在测试环境中可以将此值设置为false,方便测试。
# rules 设置引用资源的正规匹配规则，与些匹配的资源将会增加相应的域名。
# 一般会为每一个域名增加对应的 urlDomainNameRules 节点。
# '''布局'''

在实际开发中，网页模板的结构有很多相似之处，如都有相同的 页头(header)、页脚(footer)、左导航(left menu) 等。也许有人会说直接在模板里使用 ${include(‘<nowiki>filename.ht</nowiki>ml’)} 直接引用相应的子模板，这样的确可以实现，但是这种做法将目标页面与模板结构耦合在一起，如果其它结构需要显示同样的模板内容，就只能重新复制一个模板，重新用include进行引用，这样显得不够灵活，而且会出现很多重复的代码，这样不利于后期维护。

Decorator中的布局(layout)就能很好的解决这个问题，可以定义一些模板框架，最终页面由模板框架进行组装输出，这样同一个模板可以用不同框架输出。下面详细介绍layout使用

:# '''模板框架定义'''

先看一个模板框架定义的例子：

&lt;!DOCTYPE html&gt;

&lt;html lang=''"zh-CN"''&gt;

&lt;head&gt;

&lt;!-- BEGIN object : value=getHeadTags(<nowiki>RQ.cu</nowiki>rrentTemplate,"title-body") var="tag" --&gt;

&lt;title&gt;${<nowiki>tag.co</nowiki>ntent}&lt;/title&gt;

&lt;!-- END object --&gt;

&lt;meta charset=''"utf-8"''&gt;

&lt;!-- BEGIN forEach : items=getHeadTags(<nowiki>RQ.cu</nowiki>rrentTemplate,"meta") var="tag" --&gt;

<nowiki>&lt;!-- BEGIN if : test = #[tag.attributes.name not empty] --&gt;</nowiki>

&lt;meta name=''"${<nowiki>tag.attributes.name</nowiki>}"'' content=''"${<nowiki>tag.attributes.co</nowiki>ntent}"'' &gt;

&lt;!-- END if --&gt;

&lt;!-- END forEach --&gt;

&lt;link rel=''"stylesheet"'' type=''"text/css"'' href=''"../css<nowiki>/basic.cs</nowiki>s"'' /&gt;

&lt;link rel=''"stylesheet"'' type=''"text/css"'' href=''"../css<nowiki>/reset-bigger.cs</nowiki>s"'' /&gt;

<nowiki>&lt;!-- BEGIN forEach : items=listUnion([getHeadTags("</nowiki>inc<nowiki>/header.ht</nowiki>ml","link"),

                                    getHeadTags(<nowiki>RQ.cu</nowiki>rrentTemplate,"link"),

                                    getHeadTags("inc<nowiki>/footer.ht</nowiki>ml","link")]) var="tag" --&gt;

&lt;link rel=''"${<nowiki>tag.attributes.re</nowiki>l}"'' type=''"${<nowiki>tag.attributes.ty</nowiki>pe}"'' href=''"${<nowiki>tag.attributes.hr</nowiki>ef}"'' /&gt;

&lt;!-- END forEach --&gt;



<nowiki>&lt;!-- BEGIN forEach : items=listUnion([getHeadTags("</nowiki>inc<nowiki>/header.ht</nowiki>ml","script"),

                                getHeadTags(<nowiki>RQ.cu</nowiki>rrentTemplate,"script"),

                                getHeadTags("inc<nowiki>/footer.ht</nowiki>ml","script")]) var="tag" --&gt;

&lt;script type=''"text/javascript"'' src=''"${<nowiki>tag.attributes.sr</nowiki>c}"''&gt;&lt;/script&gt;

&lt;!-- END forEach --&gt;

&lt;style type=''"text/css"''&gt;

&lt;!--<nowiki> BEGIN forEach : items=listUnion([getHeadTags("inc/header.html","style-body"),</nowiki>

                            getHeadTags(<nowiki>RQ.cu</nowiki>rrentTemplate,"style-body"),

                            getHeadTags("inc<nowiki>/footer.ht</nowiki>ml","style-body")]) var="tag" --&gt;

${'''tag'''''.content''}    

&lt;!-- END forEach --&gt;

&lt;/style&gt;

<nowiki>&lt;!-- BEGIN object : value=listUnion([getHeadTags("</nowiki>inc<nowiki>/header.ht</nowiki>ml","script-body"),

                  getHeadTags(<nowiki>RQ.cu</nowiki>rrentTemplate,"script-body"),

                  getHeadTags("inc<nowiki>/footer.ht</nowiki>ml","script-body")]) var="scripts" --&gt;

&lt;script type=''"text/javascript"''&gt;

    &lt;!-- BEGIN forEach : items=scripts var="tag" --&gt;

    ${<nowiki>tag.co</nowiki>ntent}    

    &lt;!-- END forEach --&gt;

&lt;/script&gt;

&lt;!-- END object --&gt;

&lt;/head&gt;

&lt;body&gt;

&lt;div class=''"container"''&gt;

${include("inc<nowiki>/header.ht</nowiki>ml", "body")}

${include(<nowiki>RQ.cu</nowiki>rrentTemplate, "body")}

${include("inc<nowiki>/footer.ht</nowiki>ml", "body")}

&lt;/div&gt;

&lt;/body&gt;

&lt;/html&gt;

::# ''''''头信息 head'''

在head中需要将所有模板的meta、link、style、script等标签的信息全部包含进来。

# Title：使用当前模板的title, getHeadTags(<nowiki>RQ.cu</nowiki>rrentTemplate,"title-body") 取得当前模板title对象(<nowiki>RQ.cu</nowiki>rrentTemplate得到当前模板名称)。
# meta：使用当前模板的meta标签, getHeadTags(<nowiki>RQ.cu</nowiki>rrentTemplate,"meta")得到所有meta标签后通过forEach遍历渲染。
# link：所有子模板的link标签需要全部包含进来，通过getHeadTages函数得到每个模板的link标签，并将所有的link通过listUnion函数合并后遍历渲染。
# script、style：这两个标签都包含标签和脚本两种类型，都需要按link标签的方式合并后遍历渲染。
#:# '''模板内容 body'''

Body中只需要分别将各子模板的body内容include进来，到这里模板框架定义已经完成。

:# '''Layout拦截器定义'''

在<nowiki>decorator-template.xm</nowiki>l中增加如下配置：

    &lt;layout name=''"main"'' layoutFile=''"inc<nowiki>/main.ht</nowiki>ml"'' rules=''".*"''/&gt;

# layoutFile 指定模板框架文件地址。
# rules 指定正规匹配规则，模板引用名称与些匹配的模板，才会使用些框架渲染，这里所有模板都会使用此框架渲染。
## '''<nowiki>header.ht</nowiki>ml'''

&lt;head&gt;

&lt;meta charset=''"utf-8"'' /&gt;

&lt;title&gt;header&lt;/title&gt;

&lt;/head&gt;

&lt;body&gt;

&lt;div&gt;

    &lt;table border=''"1"''&gt;

        &lt;tr&gt;

            &lt;td&gt;Header&lt;/td&gt;

        &lt;/tr&gt;

    &lt;/table&gt;

&lt;/div&gt;

&lt;/body&gt;

&lt;/html&gt;

:# '''''''''<nowiki>footer.ht</nowiki>ml'''

&lt;head&gt;

&lt;meta charset=''"utf-8"'' /&gt;

&lt;title&gt;footer&lt;/title&gt;

&lt;/head&gt;

&lt;body&gt;

&lt;div&gt;

    &lt;table border=''"1"''&gt;

        &lt;tr&gt;

            &lt;td&gt;Footer&lt;/td&gt;

        &lt;/tr&gt;

    &lt;/table&gt;

&lt;/div&gt;

&lt;/body&gt;

&lt;/html&gt;

:# '''预览效果'''

现在没有对 <nowiki>hello-world.ht</nowiki>ml 做任何的修改，但是已经加上了 header与footer,如下图：

[[image:Picture 1|C:\Users\lutao\AppData\Roaming\Tencent\Users\61430709\QQ\WinTemp\RichOle\[ATSC`HV%~MI8IM8Z%D0QOB.jpg]]

# '''MVC框架集成'''

Decorator框架可以很好的和一些MVC框架集成,只需要简单配置,下面详细说明在 spring MVC、Struts2中使用Decorator。

:# ''''''Spring MVC集成'''
#:# '''引入jar包'''

如果是通过Maven构建项目，直接在<nowiki>pom.xm</nowiki>l文件中加入Decotator依赖，如下：

&lt;dependency&gt;

      &lt;groupId&gt;<nowiki>com.gi</nowiki>ants&lt;/groupId&gt;

      &lt;artifactId&gt;giants-decorator&lt;/artifactId&gt;

      &lt;version&gt;1.1&lt;/version&gt;

&lt;/dependency&gt;

也可以直接在项目中加入以下几个包：

[[image:Picture 1|C:\Users\lutao\AppData\Roaming\Tencent\Users\61430709\QQ\WinTemp\RichOle\CSXRNE$_BY[[JN)321~FT(F.jpg]]

Spring MVC 相关的包这里省略，大家可以到spring 官网了解。

::# '''增加Decorator配置'''
# Decorator框架需要初始化：初始化会加载一些模板的配置，使用<nowiki>com.giants.decorator.sp</nowiki>ringframework.DecoratorSpringInitialization 进行初始化，它实现了<nowiki>org.springframework.co</nowiki>ntext.ApplicationListener接口，在Web启动与重启时，会自动执行进行初始化，具体配置如下：

&lt;bean id=''"decoratorSpringInitialization"'' class=''"<nowiki>com.giants.decorator.sp</nowiki>ringframework.DecoratorSpringInitialization"''&gt;

        &lt;property name=''"basePath"'' value=''"template/"''/&gt;

        &lt;property name=''"configFiles"''&gt;

            &lt;list&gt;

                &lt;value&gt;<nowiki>decorator-template.xm</nowiki>l&lt;/value&gt;

            &lt;/list&gt;

        &lt;/property&gt;

    &lt;/bean&gt;

这里配置模板根目录为 template/,配置文件为 <nowiki>decorator-template.xm</nowiki>l

# 配置spring-mvc视图解析器：与配置其它视图解析器差不多，Decorator实现了自己有解析器<nowiki>com.giants.decorator.springframework.mv</nowiki>c.DecoratorLayoutViewResolver，它继承于<nowiki>org.springframework.web.servlet.vi</nowiki>ew.AbstractTemplateViewResolver，在<nowiki>spring-mvc.xm</nowiki>l具体配置如下：

&lt;bean

    class=''"<nowiki>com.giants.decorator.springframework.mv</nowiki>c.DecoratorLayoutViewResolver"''&gt;

        &lt;property name=''"suffix"'' value=''".html"'' /&gt;

        &lt;property name=''"contentType"'' value=''"text/html;charset=UTF-8"'' /&gt;

    &lt;/bean&gt;

    模板后缀为 .html 并使用UTF-8编码，现在controller 中的视图会自动使用模板渲染。

::# '''在Controller中使用模板'''

Controller中的代码与使用JSP视图的方式完全一样，不用做任何修改和调整，如下代码：

@RequestMapping(value="edit-{userId}",method=RequestMethod.''GET'')

    '''public''' ModelAndView edit(@PathVariable Integer userId) {        

        '''return''' '''new''' ModelAndView("user/edit", "user",'''this'''.userService.findUserByUserId(userId));

    }

Spring MVC会自动到 template/user目录下去找<nowiki>edit.ht</nowiki>ml模板作为视图输出。

:# '''Struts2集成'''

待续… …

