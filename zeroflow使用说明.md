# 解决场景:

本框架可以用于解决以下业务场景
1.请求接口聚合多个后端接口，业务复杂度高，请求接口之间存在强依赖关系。
2.请求接口聚合的多个后端接口，执行过程中不能存在部分失败。只能最终一致性成功,某业务逻辑点执行失败可重试执行并完成后续未执行业务。
3.请求接口聚合多个后端接口，整体请求耗时过长，影响请求响应时间。
4.业务逻辑经常变更，需要大量ABTEST测试。
典型场景：
1.多奖励派送，需要给用户派送多种奖励，例如单次需要派送唯品币，V值，优惠卷。
2.长业务流程，需要分开写入多个业务服务数据

# 框架功能介绍：
1.流程标准化，自定义流程单元执行顺序编排，前置流程单元检查配置
2.流程单元的上下文依赖关系检查
3.流程单元的异步执行，异步流程单元执行失败可以独立重试。当线程池资源不足时，会退化成同步执行。支持自定义线程池替换默认线程池。默认线程池初始100线程，等待队列3000，拒绝策略为超过线程池处理能力，退化为同步执行。
4.统一的异常重试机制，支持流程单元异常的断点重续，自动发现异常点重做并继续后续未完成的流程单元；支持多级重试，1.丢弃,不重试不入库直接将错误返回调用方，2.入库重试，记录流程快照，可通过重试继续执行，3.入库但不重试，用于无法重试的情况，记录快照排除重大故障问题。
5.预留流程业务单元降级机制，应对业务流量异常放大与后端接口异常对业务的影响。
6.完整的流程运行数据快照跟踪，方便排查跟踪问题。
7，方便的流程扩展，不影响原来业务流程，快速实现的ABTEST的要求。
 

# 框架说明
上下文数据：用于设置流程入参并保存多个业务流程单元的返回结果，数据在整个流程生命周期中存在
流程快照管理器：当流程单元出错时，用于保存完整的流程运行时数据快照，可自定义流程快照保存的位置，如数据库，队列，redis
业务流程管理器：用于定制流程单元，管理流程单元的执行顺序，支持流程单元异步执行，流程单元的前置条件检查
重试管理器：用于执行重试，将失败的流程断点重试，自动发现异常点执行重试，并完成后续未完成流程单元。

# 使用说明
# 1.定义流程快照管理器TFlowLogHandler，继承BaseFlowLogHandler，记录异常流程快照数据的存储与读取
重写saveExceptionLog(ErrorLog log)用于保存异常快照
重写updateExceptionLog(ErrorLog log)用于更新重试失败的快照数据
重写List<ErrorLog> getErrorLogList();每次需要重试的流程异常数据
`@Slf4j
public class TFlowLogHandler extends BaseFlowLogHandler {
    private EnhanceLogger elog = EnhanceLogger.of(log);
    @Override
    protected void saveExceptionLog(ErrorLog log) {
        elog.info(LogEvent.of("TflowInvoker-saveExceptionLog", "保存错误日志数据")
                .others("log", log)
        );
    }
    @Override
    protected void updateExceptionLog(ErrorLog log) {
        elog.info(LogEvent.of("TflowInvoker-updateExceptionLog", "更新错误日志数据")
                .others("log", log)
        );
    }
    @Override
    public List<ErrorLog> getErrorLogList() {
        ErrorLog log = new ErrorLog();
        String context = "{\"flowName\":\"retry-Flow\",\"t2Result\":\"i am retry\",\"t3Result\":[],\"uniqueCode\":\"uuid:123456789\",\"userID\":00000001}";
        String commandRecord = "[\"T2\"]";
        log.setContext(context);
        log.setCommand_record(commandRecord);
        ArrayList<ErrorLog> list = new ArrayList<ErrorLog>();
        list.add(log);
        return list;
    }
}
`

# 2.定义上下文数据，继承BaseContext，定义流程全生命周期的数据，包含入参与流程单元的执行结果
本例类为MyData，定义了1个流程入参字段inputParam,2个流程返回结果字段用于保存流程单元T2和T3的返回结果
 `@Data
public class MyData extends BaseContext {
    public String t2Result="";
    public List<String > t3Result=new ArrayList<String>();
}`

# 3.定义流程管理器TFlowHandle，继承BaseFlowHandler<上下文数据>
本例流程的上下文的Mydata,定义了3个流程单元T1,T2,T3，流程的可抛出的异常类型包含以下三种
CriticalException   致命异常，只保存异常时的流程快照，不可重试。
RetryException      重试异常，保存异常时的流程快照，本异常可以执行重试
DiscardException    丢弃异常，不保存，只接将结果返回给调用方，一般于用参数检验错误，或者实现幂等检查的返回。
其它的错误异常，统一会转成CriticalException类型。

流程单元注解@Unit  说明
name  String  单元名称（必填）  
order   int      执行顺序（必填）  按小到大排序
asyn    boolean （可选）     是否异步  true开启异步，false同步。默认同步
enable boolean （可选）     是否启用流程单元 true启用，false不启用。默认启用
preCheck  String[] （可选）     前置检查条件  默认不检查前置判断

重写FlowResult getResult()用于定义流程执行完后返回的数据结果
`public class TFlowHandle extends BaseFlowHandler<MyData> {
    private TestBiz flow = new TestBiz();

    public TFlowHandle() {
        super();
    }

    @Override
    protected FlowResult getResult() {
        FlowResult<MyData> result = new FlowResult();
        result.setCode(200);
        result.setMsg("成功");
        result.setData(getContext());
        return result;
    }
    @Unit(name = "T1", order = 1, asyn = false)
    public void T1() throws InterruptedException, CriticalException {
        System.out.println("########T1");
        flow.T1(123456L);
    }
    @Unit(name = "T2", order = 2,asyn = false, preCheck = {"T1"})
    public void T2() throws RetryException, InterruptedException {
        System.out.println("########T2");
        this.getContext().setT2Result(flow.T2());
    }
    @Unit(name = "T3", order = 3, preCheck = {"T1", "T2"})
    public void T3() throws DiscardException {
        System.out.println("########T3");
        this.getContext().setT3Result(flow.T3("T0001"));
    }
}
`

本例定义了流程，执行流程T1->T2->T3,其中T2需要强制检查T1已完成才可执行，T3需要强制检查T1,T2都完成才可以执行，并且T3开启异步执行，主流程不等待T3执行完成便返回结果。

# 3.1流程框架的继承扩展
由于经常需要做流程的变更，例如需要对目前的流程做扩展增加T4流程单元，或者对其中T1单元做业务逻辑变更，此时需要流程实现灵活扩展在不影响已有业务的情况下方便实现ABtest的要求，以下介绍如何以TFlowHandle为原型，扩展新的流程T2FlowHandle实现ABTEST。
生成流程T2FlowHandle，对T1流程内容修改，增加T4流程单元并放在流程的最后一步执行
`public class T2FlowHandle extends  TFlowHandle{

    private TestBiz flow = new TestBiz();

    public T2FlowHandle() {
        super();
    }


    @Unit(name = "T1", enable = true,order = 1, asyn = true)
    public void T1() throws InterruptedException, CriticalException {
        System.out.println("########T4");
        flow.T1(3333L);
    }

    @Unit(name = "T5", order = 8,asyn = false)
    public void T5() throws RetryException, InterruptedException {
        System.out.println("########T5");
        this.getContext().setT2Result(flow.T2());
    }

    @Unit(name = "T6", order = 9)
    public void T6() throws DiscardException {
        System.out.println("########T6");
        this.getContext().setT3Result(flow.T3("T0001"));
    }

}
`
T1重写流程TFlowHandle的T1流程单元的逻辑，T4是新添加的流程单元，执行顺序为8，不开启异步。T2FlowHandle流程执行顺序为T1->T2->T3->T4，流程执行逻辑继承于TFlowHandle，但新增一个T4流程单元

如果需要不仅重写业务逻辑，还需要修改流程单元属性也是可以的，例如重写T1流程单元属性order从1修改为99，如果子类重写时不添加@unit，即默认使用父类的单元配置属性
 

# 4.ZeroFlow的使用说明
# 4.1执行TFlowHandle流程
 @Test
    public void execFlowT2() throws Exception {
        elog.info(LogEvent.of("TestFlow-execFlow", "执行流程"));
        //定义上下文数据，构建流程入参
        MyData data = new MyData();
        data.setUniqueCode("uuid:123456789");
        data.setFlowName("TestFlow");
        data.setUserID(123456);
        //创建流程
        BaseFlowHandler handle = new T2FlowHandle();
        //设置上下文对象，设置日志管理器
        handle.setContext(data).setFlowLogHandler(TFlowLogHandler.class);
        //执行线程
        FlowResult<MyData> result = handle.invoke();
        elog.info(LogEvent.of("TestFlow-execFlow", "流程执行结果")
                .analyze("result", result)
        );
        
    }


# 4.2.重试T2FlowHandle的异常数据
 @Test
    public void retry() throws Exception {
        elog.info(LogEvent.of("TestFlow-retry", "执行重试流程"));
            //设置需要重试的流程，流程需要用到的日志管理器
            RetryInvoke invoke = new RetryInvoke(T2FlowHandle.class, TFlowLogHandler.class);
            //执行重试
            invoke.invoke();
    }


