在业务系统开发过程中，权限管理是一个复杂的话题，也是一个灵活的话题。围绕如何抽象一套完善的权限管理体系，业界也诞生了一组权限模型，这些权限模型各有各的应用场景，例如 Spring Security 采用的就是 RBAC 模型。
在本讲内容中，我们将首先分析业界常见的权限模型，然后继续对 Spring Security 原理进行切入，详细分析该框架实现访问授权的设计思想和底层机制。
权限模型包括哪些、DAC和MAC权限模型的区别是什么
在日常开发过程中，我们接触到的常见权限模型包括DAC（Discretionary Access Control，自主访问控制）、MAC（Mandatory Access Control，强制访问控制）、RBAC（Role-based Access Control，基于角色访问控制）以及ABAC（Attribute-based Access Control，基于属性访问控制）等。
请注意，这些权限模型并不仅仅用来满足 Java 应用程序的安全控制需求，而是可以应用到任何与访问授权相关的业务场景，可以说无处不在。因此，在今天内容的开头，我们有必要对这些权限模型做一些展开，一方面有助于理解接下来要介绍的权限模型实现方案，另一方面也为后续的进一步学习打好基础。
从本质来说，无论哪种权限模型，我们都可以抽象出三个基本的要素，即用户、资源和策略。这里的用户和资源我们前面已经介绍过，而策略决定了用户和不同功能之间的具体交互方式。例如，就 DAC 模型而言，所谓的自主指的就是拥有某种权限的用户，可以把权限赋予其他用户。而 MAC 模型则不同，在该模型中资源及用户均有各自的权限标识，用户能否对对象进行操作，取决于权限标识的对照关系。这种模型的优势就是实现了资源与用户的双重验证，确保资源的交叉隔离，提高安全性。

注：
DAC模型是指对象（比如程序、文件、进程）的拥有者可以任意修改或者授予此对象相应的权限。
MAC权限模型是一种强制访问控制模型，它强调安全性。在MAC模型中，会对资源和主体进行分类和分级，例如等级分为：秘密级、机密级、绝密级；类别分为：军事人员、财务人员、行政人员等。当一个操作同时满足A和B时，允许操作。A规定资源可以被哪些类别的主体进行哪些操作，B规定主体可以对哪些等级的资源进行哪些操作。MAC是ACL的另一种实现，它在系统中对资源与主体都划分类别与等级，并实现资源与主体的双重验证，确保资源的交叉隔离，提高安全性 。

什么是ABAC权限模型、RBAC和ABAC的权限模型的区别是什么
可以说，RBAC 模型是业务系统设计过程中应用最为广泛的一种权限模型。关于 RBAC 模型的详细讨论你可以回顾[第 3 讲《访问授权：如何确保对请求访问范围进行控制？》](https://juejin.cn/book/7226982735611428924/section/7230033179137015867)中的内容。通过合理设计权限和角色之间的映射关系和层次结构，这种模型实际上可以解决大部分的权限设计问题。
那么，与 RBAC 模型类似的 ABAC 模型到底是什么呢？它有什么样的存在意义？我们继续往下看。
ABAC 模型中的第一个 A 就是属性（Attribute）的意思，而用户主体、资源以及环境都具备一组属性。ABAC 模型规定了哪些属性的主体可以对哪些属性的资源在哪些属性的环境下执行哪些操作。从这个角度讲，RBAC 模型实际上是 ABAC 模型的一种特例，侧重于关注资源侧的属性。ABAC 模型是一个可以以最细颗粒度来管理权限的模型。它可以让设计者利用任何一个用户属性、环境属性，或者多个属性之间的交集、并集等来组合出动态的权限判断逻辑。
ABAC 模型的结构如下图所示：

作为总结，我们发现 ABAC 模型和 RBAC 模型有很多相通的地方，相比较而言，ABAC 模型应用起来更为灵活，符合未来发展的方向。

在[第 3 讲《访问授权：如何确保对请求访问范围进行控制？》](https://juejin.cn/book/7226982735611428924/section/7230033179137015867)中，我们已经分析了 Spring Security 中所提供的授权功能。结合本讲内容，我们不难发现 Spring Security 使用的是经典的 RBAC 授权模型。我们知道，使用这一授权模型的方法很简单，开发人员只需要借助于 HttpSecurity 对象所提供的一组工具方法就能实现复杂场景下的访问控制。
使用上简单的功能往往内部实现都不会很简单，因此，今天我将和你一起深入分析授权功能背后的实现机制。针对这一功能，Spring Security 在实现过程上采用了很多优秀的设计理念和开发技巧，值得我们深入学习。
授权整体流程可以提取为哪三步
针对权限模型，我们可以提炼一定的学习方法。我们明确，对用请求的访问控制本质上一个拦截操作，我们可以通过 AOP 等技术手段实现对请求的灵活拦截。一旦拦截成功，我们就可以基于请求本身所携带的用户权限信息。最后，基于这些权限信息，我们就可以基于一定的规则执行具体的授权操作。我们可以通过如下所示的三个步骤对授权整体流程进行抽象：

接下来，我们基于 Spring Security 框架对上述授权流程的基本原理进行分析，然后再逐步对授权流程中的细节进行展开讨论。为了更好地理解授权整体流程，我们先来简单回顾 Spring Security 中的访问授权控制方法，如下所示：
http
.authorizeRequests()
.anyRequest()
.hasAuthority("CREATE"); 
Spring Security是如何对请求进行拦截的
那么，上述配置是如何发挥作用的呢？实际上在 Spring Security 中，存在一个叫 FilterSecurityInterceptor 的拦截器，它的核心功能就是对权限控制过程进行拦截，也就是用来判定该请求是否能够访问目标 HTTP 端点。FilterSecurityInterceptor 是整个权限控制的第一个环节，我们把它称为请求拦截。请求拦截通常会采用管道-过滤器模式进行实现，关于这一架构模式的讨论我们放在下一讲中进行展开。
Spring Security是如何获取权限配置的
现在，我们已经可以对请求进行拦截了，拦截的目的就是获取该请求中的目标资源和权限信息，从而对访问过程进行权限控制。这个步骤可以被归纳为是权限配置的获取。具体来说，Spring Security 提供了一个 SecurityMetadataSource 接口来代表权限配置的抽象。SecurityMetadataSource 接口定义了一组方法来操作权限配置，具体权限配置的表现形式是 ConfigAttribute 接口。在这一步骤，我们能够把配置信息转变为具体的 ConfigAttribute。
什么是访问决策、Spring Security如何执行决策
有了权限配置信息，那么下一步我们就可以基于这些配置信息来对用户访问权限进行判断和控制。我们把这个步骤称为访问决策（Access Decision）。对应的，Spring Security 内置了一个 AccessDecisionManager 接口来执行具体的决策过程。在底层实现原理上，Spring Security 则是使用访问决策投票器（AccessDecisionVoter）组件类对授权决策进行表决。
作为总结，我们可以梳理 Spring Security 的授权整体工作流程并得出如下所示的时序图：


接下来，我们将基于上图分别对 Spring Security 中的核心组件进行讨论，并给出源码级的原理分析。
首先，我们来到 FilterSecurityInterceptor，看看它是怎么实现对请求进行拦截的。我们先来看它的定义，如下所示：
public class FilterSecurityInterceptor extends AbstractSecurityInterceptor implements Filter {

    public void invoke(FilterInvocation fi) throws IOException, ServletException {

        ...
        InterceptorStatusToken token = super.beforeInvocation(filterInvocation);

        try {
            filterInvocation.getChain().doFilter(filterInvocation.getRequest(), filterInvocation.getResponse());
        }
        finally {
            super.finallyInvocation(token);
        }

        super.afterInvocation(token, null);
    }
}

可以看到，FilterSecurityInterceptor 实现了 Servlet 的 Filter 接口，并覆写了 invoke() 方法。在这个 invoke() 方法中，FilterSecurityInterceptor 的做法是基于 HTTP 请求调用了基类 AbstractSecurityInterceptor 中的 beforeInvocation() 方法来获取一个 InterceptorStatusToken 对象。在这个 InterceptorStatusToken 对象中，就包含了代表权限信息的 ConfigAttribute 对象集合，如下所示：
public class InterceptorStatusToken {
    ...
    //用户权限信息
    private Collection<ConfigAttribute> attr;
}

我们来到 beforeInvocation() 方法，该方法的主流程如下所示：
protected InterceptorStatusToken beforeInvocation(Object object) {		
…
//获取 ConfigAttribute 集合
Collection<ConfigAttribute> attributes = this.obtainSecurityMetadataSource().getAttributes(object);

…
//获取认证信息
Authentication authenticated = authenticateIfRequired();

//执行授权
try {
    this.accessDecisionManager.decide(authenticated, object, attributes);
}
catch (AccessDeniedException accessDeniedException) {
    …
}
    …
}


可以看到，这里从配置好的 SecurityMetadataSource 中获取当前请求所对应的 ConfigAttribute，即权限信息。那么，这个 SecurityMetadataSource 又是怎么来的呢？
通过翻阅 FilterSecurityInterceptor 的调用关系，我们发现初始化该类的地方是在 AbstractInterceptUrlConfigurer 类中。而 SecurityMetadataSource 对象的创建则是基于 AbstractInterceptUrlConfigurer 中所提供的如下抽象方法：

abstract FilterInvocationSecurityMetadataSource createMetadataSource(H http);
这个方法的实现过程由 AbstractInterceptUrlConfigurer 的子类 ExpressionUrlAuthorizationConfigurer 提供。从命名上看，该类基于表达式对 URL 进行解析，这就让我们联想到在[第 3 讲《访问授权：如何确保对请求访问范围进行控制？》](https://juejin.cn/book/7226982735611428924/section/7230033179137015867)中介绍的 access() 方法。我们发现 access() 方法返回的结果就是一组 ConfigAttribute，这样就完成了获取权限配置的解析过程。
有了权限配置，最后我们要做的就是基于这些配置信息执行授权决策，这就需要引出进行授权决策的入口类 AccessDecisionManager，该类最核心的方法就是如下所示的 decide() 方法，前面我们已经看到了这个方法的执行过程：
this.accessDecisionManager.decide(authenticated, object, attributes);


Spring Security 存在哪几种决策策略
在 Spring Security 中存在三种不同的决策策略，分别是：
● AffirmativeBased：一票通过策略，默认；
● UnanimousBased：一票否决策略；
● ConsensusBased：少数服从多数策略。
我们来看一下默认的 AffirmativeBased 策略，它的实现方法如下所示：
public void decide(Authentication authentication, Object object, Collection<ConfigAttribute> configAttributes) throws AccessDeniedException {
    int deny = 0;

    for (AccessDecisionVoter voter : getDecisionVoters()) {
        int result = voter.vote(authentication, object, configAttributes);

        switch (result) {
            case AccessDecisionVoter.ACCESS_GRANTED:
		return;

            case AccessDecisionVoter.ACCESS_DENIED:
		deny++;
                break;

            default:
		break;
        }
    }

    if (deny > 0) {
        throw new AccessDeniedException(messages.getMessage("AbstractAccessDecisionManager.accessDenied", "Access is denied"));
    }

    checkAllowIfAllAbstainDecisions();
}

可以看到这里把真正计算是否具有访问权限的过程委托给了一组 AccessDecisionVoter 对象，当前只要存在任何一个赞同票就代表授权通过。AccessDecisionVoter 同样是一个接口，提供了如下所示的 vote() 方法：
public interface AccessDecisionVoter<S> {

    int vote(Authentication authentication, S object, Collection<ConfigAttribute> attributes);
}


对于通过 access() 等方法发起的 HTTP 请求，背后使用到的 AccessDecisionVoter 实际上就是 WebExpressionVoter，它的 vote() 方法如下所示：
public int vote(Authentication authentication, FilterInvocation fi, Collection<ConfigAttribute> attributes) {
    …
    WebExpressionConfigAttribute weca = findConfigAttribute(attributes);

    …
    EvaluationContext ctx = webExpressionConfigAttribute.postProcess(this.expressionHandler.createEvaluationContext(authentication, filterInvocation), filterInvocation);
    boolean granted = ExpressionUtils.evaluateAsBoolean(webExpressionConfigAttribute.getAuthorizeExpression(), ctx);
    if (granted) {
        return ACCESS_GRANTED;
    }

    return ACCESS_DENIED;
}
这里借助于 ExpressionUtils 工具类来执行权限判断，它的 evaluateAsBoolean() 方法如下所示：
public static boolean evaluateAsBoolean(Expression expr, EvaluationContext ctx) {
    try {
        return expr.getValue(ctx, Boolean.class);
    }
    catch (EvaluationException e) {
        …
    }
}
显然，最终的评估过程只是简单使用了 Spring 所提供的 SpEL 表达式语言而已。
作为总结，我们把这一流程中涉及到的核心组件以类图的形式进行了梳理，如下所示：

小结与预告
本讲继续关注 Spring Security 框架的基本原理，我们的讨论对象是权限模型和访问授权流程。在 Spring Security 中，针对用户访问授权过程同样做了高度抽象，并提供一组非常具有参考价值的类层结构和方法体系。基于 Spring Security 中的抽象，开发人员可以掌握一套通用的权限模型设计和实现方法，我们给出了对应的代码解析。
在本讲内容中，我们引出了一个 FilterSecurityInterceptor 拦截器，本质上它是一个过滤器组件，而过滤器在请求-响应类的框架中应用非常广泛，Spring Security 框架也不例外。下一讲我们讲基于 Spring Security 框架讨论“请求过滤：如何基于管道-过滤器架构扩展安全性？”这一话题。