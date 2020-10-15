# 參考資料
[https://www.hutool.cn/docs/#/core/%E5%B7%A5%E5%85%B7%E7%B1%BB/%E5%94%AF%E4%B8%80ID%E5%B7%A5%E5%85%B7-IdUtil](https://www.hutool.cn/docs/#/core/%E5%B7%A5%E5%85%B7%E7%B1%BB/%E5%94%AF%E4%B8%80ID%E5%B7%A5%E5%85%B7-IdUtil)

[https://developer.aliyun.com/article/772913](https://developer.aliyun.com/article/772913)

# SnowFlake.java

```
public class SnowFlake {
	/**
	 * 起始的时间戳
	 */
	private final static long START_STMP = 1480166465631L;

	/**
	 * 每一部分占用的位数
	 */
	private final static long SEQUENCE_BIT = 12; // 序列号占用的位数
	private final static long MACHINE_BIT = 5; // 机器标识占用的位数
	private final static long DATACENTER_BIT = 5;// 数据中心占用的位数

	/**
	 * 每一部分的最大值
	 */
	private final static long MAX_DATACENTER_NUM = -1L ^ (-1L << DATACENTER_BIT);
	private final static long MAX_MACHINE_NUM = -1L ^ (-1L << MACHINE_BIT);
	private final static long MAX_SEQUENCE = -1L ^ (-1L << SEQUENCE_BIT);

	/**
	 * 每一部分向左的位移
	 */
	private final static long MACHINE_LEFT = SEQUENCE_BIT;
	private final static long DATACENTER_LEFT = SEQUENCE_BIT + MACHINE_BIT;
	private final static long TIMESTMP_LEFT = DATACENTER_LEFT + DATACENTER_BIT;

	private long datacenterId; // 数据中心
	private long machineId; // 机器标识
	private long sequence = 0L; // 序列号
	private long lastStmp = -1L;// 上一次时间戳

	public SnowFlake(long datacenterId, long machineId) {
        if (datacenterId > MAX_DATACENTER_NUM || datacenterId < 0) {
        	System.out.println("datacenterId can't be greater than MAX_DATACENTER_NUM or less than 0");
            throw new IllegalArgumentException("datacenterId can't be greater than MAX_DATACENTER_NUM or less than 0");
        }
        if (machineId > MAX_MACHINE_NUM || machineId < 0) {
        	System.out.println("machineId can't be greater than MAX_MACHINE_NUM or less than 0");
            throw new IllegalArgumentException("machineId can't be greater than MAX_MACHINE_NUM or less than 0");
        }
        this.datacenterId = datacenterId;
        this.machineId = machineId;
    }

	/**
	 * 产生下一个ID
	 *
	 * @return
	 */
	public synchronized long nextId() {
		long currStmp = getNewstmp();
		if (currStmp < lastStmp) {
			throw new RuntimeException("Clock moved backwards.  Refusing to generate id");
		}

		if (currStmp == lastStmp) {
			// 相同毫秒内，序列号自增
			sequence = (sequence + 1) & MAX_SEQUENCE;
			// 同一毫秒的序列数已经达到最大
			if (sequence == 0L) {
				currStmp = getNextMill();
			}
		} else {
			// 不同毫秒内，序列号置为0
			sequence = 0L;
		}

		lastStmp = currStmp;

		return (currStmp - START_STMP) << TIMESTMP_LEFT // 时间戳部分
				| datacenterId << DATACENTER_LEFT // 数据中心部分
				| machineId << MACHINE_LEFT // 机器标识部分
				| sequence; // 序列号部分
	}

	private long getNextMill() {
		long mill = getNewstmp();
		while (mill <= lastStmp) {
			mill = getNewstmp();
		}
		return mill;
	}

	private long getNewstmp() {
		return System.currentTimeMillis();
	}

	/**
	 * 单例对象
	 * 关键字 volatile 让变量在线程间可见
	 */
	private volatile static SnowFlake snowFlake = null;
	/**
	 * 单例模式获取对象<br>
	 * <p>
	 * 原理：<br>
	 * 假如线程1先判断有没有对象，没有就进同步代码块创建对象，这时第二个线程也来了，他判断也没有实例对象，也进同步代码块，
	 * 但是这时候它判断线程1正在持有锁，所以2进不去，当线程1创建对象并释放锁之后，线程2得到锁，进入同步代码块，但是这时发现s不等于null，函数就直接返回对象给线程二了，之后的线程都是可以直接拿到对象了。
	 * 这样只要创建了对象其它线程进来不必一直判断锁，提高了效率
	 * <p>
	 * @param datacenterId
	 * @param machineId
	 * @return
	 */
	public static SnowFlake getInstance(long datacenterId, long machineId) {
		if (snowFlake == null) {
			synchronized (SnowFlake.class) {
				if (snowFlake == null) {
					snowFlake = new SnowFlake(datacenterId, machineId);
				}
			}
		}
		return snowFlake;
	}

//	public static void main(String[] args) throws UnknownHostException {
//		long datacenterId = 1;
//		
//		String ip = InetAddress.getLocalHost().getHostAddress();
//		String lastIpNum = ip.substring(ip.lastIndexOf(".")+1);
//		long machineId = Long.parseLong(lastIpNum);
//		
//		System.out.println(ip);
//		System.out.println(machineId);
//		
//		SnowFlake snowFlake = new SnowFlake(datacenterId, machineId);
//
//		for (int i = 0; i < (1 << 12); i++) {
//			System.out.println(snowFlake.nextId());
//		}
//
//	}
}

```

# SnowFlakeUtil.java
```
public class SnowFlakeUtil {
	
	public static long genIdByLocalHost() {

		long datacenterId = 1;
		
		String ip = InetAddress.getLocalHost().getHostAddress();
		String lastIpNum = ip.substring(ip.lastIndexOf(".")+1);
		long machineId = Long.parseLong(lastIpNum);
		
		System.out.println(datacenterId);
		System.out.println(machineId);
		SnowFlake snowFlake = SnowFlake.getInstance(datacenterId, machineId);
		
		return snowFlake.nextId();
	}
	
	public static void main(String[] args) {
		//新建线程池（5个线程）
        ExecutorService threadPool = Executors.newFixedThreadPool(5);
        for (int i = 1; i <= 5; i++) {
            threadPool.submit(() -> {
            	long id;
		id = SnowFlakeUtil.genIdByLocalHost();
		System.out.println(id);
            });
        }
        threadPool.shutdown();
	}
}
```