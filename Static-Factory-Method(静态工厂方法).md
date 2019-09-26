静态工厂方法实际上不属于 23 种设计模式，但是它简单且非常实用，所以我们非常有必要掌握静态工厂方法的用法及其优缺点。

在 Java 中，如果想要获得一个类的对象实例的话，可以通过关键字 new 来调用这个类的构造方法来获得，现在我们也可以使用静态工厂方法来获得一个类的实例对象，本质上，静态工厂方法获取实例就是在静态工厂方法里使用 new 来调用构造方法来创建对象。

比如，在 Java 中要想获取 Boolean 对象的话，我们可以直接 new 调用构造方法获得：
```java
Boolean b = new Boolean(true);
```
通过看源码发现，上面的构造方法不建议使用了，推荐使用静态工厂方法：
```java
Boolean b = Boolean.valueOf(true);
```
其中 valueof 就是一个静态工厂方法，它的源码如下：
```java
public static final Boolean TRUE = new Boolean(true);

public static final Boolean FALSE = new Boolean(false);

public static Boolean valueOf(boolean b) {
    return (b ? TRUE : FALSE);
}
```

那么使用静态工厂方法代替 new 调用构造方法获取实例对象，到底有什么优势？又有什么劣势呢？

## 优势
### 1. 静态工厂方法有自己的方法名(可读性更强)
我们知道构造方法的名字就是类的名字，我们如果通过构造方法来创建对象的话，我们只能知道这个对象是什么类型的，但是我们很难看出这个对象的业务含义；而如果通过静态工厂方法获取对象的话，我们可以通过静态工厂方法的方法明治知道这个对象的业务含义。

比如调用构造方法创建一个 BigInteger 的对象：
```java
BigInteger i = new BigInteger(2, 3, new Random());
```
那么从上面创建对象的代码中，我们可以看出对象的类型是 BigInteger，但是你能看出对象 `i` 的业务含义吗？ 我相信你是看不出来的，不过我可以告诉你上面的对象 `i` 表示的是一个质数

如果我们使用 BigInteger 中的静态工厂方法来代替上面的构造方法：
```java
BigInteger i = BigInteger.probablePrime(2, new Random());
```
那么我们从上面的静态工厂方法的方法名 probablePrime 是不是就可以看出我们得到的 BigInteger 是一个质数呢。

我们再来举一个例子，设计一个类来生成指定范围内的随机数，如下代码：
```java
package com.twq.factory.simple;

import java.util.Random;

public class RandomIntGenerator {
    private int min;
    private int max;

    /**
     *  返回指定范围内的随机数
     * @return
     */
    public int getRandomNum() {
        Random random = new Random();
        return random.nextInt(max - min) + min;
    }
}

```
那么成员变量 min、max 我们可以通过构造方法传入，如下：
```java
/**
 *  指定范围为 min 到 max
 * @param min
 * @param max
 */
public RandomIntGenerator(int min, int max) {
    this.min = min;
    this.max = max;
}

/**
 *  指定范围为 min 到 Integer.MAX_VALUE
 * @param min
 */
public RandomIntGenerator(int min) {
    this.min = min;
    this.max = Integer.MAX_VALUE;
}
```
当我们尝试再增加一个只传入最大值的构造方法的时候，则出现了编译错误：

![image](BFFAD0B46D984CE7A64D6E56996AA2EF)

这个是因为这两个构造方法相冲突了。

以上使用构造方法来传入参数除了会出现上面的问题之外，还会使得客户端的可读性变差，如下：
```java
public static void main(String[] args) {
    RandomIntGenerator generator1 = new RandomIntGenerator(2, 10);

    RandomIntGenerator generator2 = new RandomIntGenerator(10);
}
```
以上调用构造方法的时候，我们根本看不出两个对象的业务含义，需要去看这个构造方法的源码(或者注释)才能确定这个构造方法的业务含义才能搞清楚。所以说使用构造方法来创建对象的话，可读性太差

可以使用静态工厂方法来解决上面的两个问题，如下使用 between、biggerThan、smallerThan 三个静态工厂方法来代替上面的 3 个构造方法：
```java
package com.twq.factory.simple;

import java.util.Random;

public class RandomIntGenerator {
    private int min;
    private int max;

    /**
     *  指定范围为 min 到 max
     * @param min
     * @param max
     */
    public RandomIntGenerator(int min, int max) {
        this.min = min;
        this.max = max;
    }

    public static RandomIntGenerator between(int min, int max) {
        return new RandomIntGenerator(min, max);
    }

    public static RandomIntGenerator biggerThan(int min) {
        return new RandomIntGenerator(min, Integer.MAX_VALUE);
    }

    public static RandomIntGenerator smallerThan(int max) {
        return new RandomIntGenerator(Integer.MIN_VALUE, max);
    }

    /**
     *  返回指定范围内的随机数
     * @return
     */
    public int getRandomNum() {
        Random random = new Random();
        return random.nextInt(max - min) + min;
    }

}
```
这样在客户端调用创建对象的代码的可读性就很好了，如下：
```java
public static void main(String[] args) {
    RandomIntGenerator generator1 = RandomIntGenerator.between(2, 10);

    RandomIntGenerator generator2 = RandomIntGenerator.smallerThan(39);
}
```
以上我们可以总结出，**使用静态工厂方法的可读性更强**

JDK 中使用静态工厂方法：
1. LocalDate.now()
2. Pattern.compile()

### 2. 静态工厂方法可以控制对象的数量
当我们每次通过 new 调用构造方法的时候，都会创建一个新的对象，但是有很多场景下我们都需要控制对象的数量，比如前面我们讲过的单例模式，如果需要控制对象数量的话，我们需要使用静态工厂方法来获取对象了。

比如前面我们看到的 Boolean 中的静态工厂方法：
```java
public static final Boolean TRUE = new Boolean(true);

public static final Boolean FALSE = new Boolean(false);

public static Boolean valueOf(boolean b) {
    return (b ? TRUE : FALSE);
}
```
`valueOf` 最多只能创建 2 个对象实例。这样不需要每次都创建对象，可以改善性能。

静态工厂方法除了可以控制对象的数量外，还可以控制对象是否先放在缓存中，比如：
```java
Integer integer = Integer.valueOf(20);
```
Integer 的 valueOf 方法会先从缓存中查找对应的对象，如果缓存中没有的话，再创建新的对象，源代码如下：
```java
// 先从缓存中查询对象，如果缓存中没有的话，再创建新的对象
public static Integer valueOf(int i) {
    // 当整型的值在一定的范围内的话，则从缓存中查询
    if (i >= IntegerCache.low && i <= IntegerCache.high)
        return IntegerCache.cache[i + (-IntegerCache.low)];
    return new Integer(i);
}

// IntegerCache 的源码如下：
private static class IntegerCache {
    // 缓存的最小值
    static final int low = -128;
    // 缓存的最大值，这个值可以通过配置来配置
    static final int high;
    // 使用数组来缓存一定范围的 Integer 对象
    static final Integer cache[];

    static {
        // 默认的最大值是 127，也就是说默认缓存的值是 [-128，127]
        int h = 127;
        // 拿到配置的最大值
        String integerCacheHighPropValue =
            VM.getSavedProperty("java.lang.Integer.IntegerCache.high");
        if (integerCacheHighPropValue != null) {
            try {
                int i = parseInt(integerCacheHighPropValue);
                // 在配置的最大值和 127 之间取最大值
                i = Math.max(i, 127);
                // 最大值不能大于 Integer.MAX_VALUE - (-low) -1
                // 因为数组的最大长度是 Integer.MAX_VALUE (因为数组的属性 length 是 int 类型的)
                h = Math.min(i, Integer.MAX_VALUE - (-low) -1);
            } catch( NumberFormatException nfe) {
                // If the property cannot be parsed into an int, ignore it.
            }
        }
        high = h;
        
        // 将最小值到最大值的 Integer 对象缓存到数组中
        // 这里需要注意的是：会将负数转成正数，因为数组的 index 是从 0 开始的
        cache = new Integer[(high - low) + 1];
        int j = low;
        for(int k = 0; k < cache.length; k++)
            cache[k] = new Integer(j++);

        // range [-128, 127] must be interned (JLS7 5.1.7)
        assert IntegerCache.high >= 127;
    }

    private IntegerCache() {}
}
```
总结下，使用静态工厂方法可以控制对象的创建过程：
1. 控制对象的数量
2. 先从缓存中拿到对象，拿不到的话则创建对象
3. 也可以先创建对象，然后将对象放到缓存中，然后下次调用的时候就从缓存中获取

以上都可以改善程序的性能。

### 3. 静态工厂方法可以得到返回类型的任何子类对象
我们在 Java SE 的基础模块中讲了一个发送消息的例子，代码如下：
```java

/**
* 消息发送的接口
*  接口名和类名一般用名词，方法名一般用动词
*/ 
interface MessageSender {
	public void send();
}

/**
* 短信发送具体实现类
*/
class SmsSender implements MessageSender {
	public void send() {
		System.out.println("通过短信发送消息");
	}
}

/**
* 邮件发送具体实现类
*/
class Mail2Sender implements MessageSender {
	public void send() {
		System.out.println("通过邮件发送消息");
	}
}

/**
* 邮件发送具体实现类
*/
class WechatSender implements MessageSender {
	public void send() {
		System.out.println("通过微信发送消息");
	}
}

/**
*
*	生产 MessageSender 实例对象的工厂
*/
class SenderFactory {
	/**
	* 根据传进来的类型返回一个 MessageSender 的实例对象
	* 是一个生产对象的工厂
	* 方法的返回值的编译时类型是 MessageSender
	*/
	public static MessageSender getInstance(String type) {
		if (type == "sms") {
			return new SmsSender();
		} else if (type == "mail") {
			return new Mail2Sender();
		} else if (type == "wechat") {
			return new WechatSender();
		} else {
			System.out.println("不支持的类型：" + type);
			return null;
		}
	}
}

public class TestFactoryMethod {
	public static void main(String[] args) {
		// 使用短信发送消息	
		// 客户端
		// 直接使用子类的话，使得程序的耦合性太强
		
		MessageSender sms = SenderFactory.getInstance("wechat");
		sms.send();
	}
}
```
类 SenderFactory 中的静态工厂方法 getInstance 的返回类型是一个接口，那么在这个工厂方法中可以返回这个接口的任何子类的对象，这样极大的提高了代码的灵活性，这个实际上就是面向接口编程的一种表现

而且上面的工厂方法返回的对象还是根据传递的参数不一样而不一样，在 JDK 中也有这样设计的类，那就是 `java.util.EnumSet` ， EnumSet 是枚举类的 Set 集合，EnumSet 不允许重复的枚举实例。在创建 EnumSet 的时候会调用 EnumSet 中的一个静态工厂方法：
```java
public static <E extends Enum<E>> EnumSet<E> noneOf(Class<E> elementType) {
    // 拿到指定枚举类中所有的枚举实例
    Enum<?>[] universe = getUniverse(elementType);
    if (universe == null)
        throw new ClassCastException(elementType + " not an enum");
    // 根据枚举实例的个数来返回不同的 EnumSet 的子类实现
    if (universe.length <= 64)
        return new RegularEnumSet<>(elementType, universe);
    else
        return new JumboEnumSet<>(elementType, universe);
}
```
从上我们可以看出使用静态工厂方法的优势：
- 返回的对象可以是返回类型的任何子类类型
- 方法的参数不同，得到的对象的类型也不一样

## 劣势

