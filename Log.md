### DBUtils.loadDriver() && DriverProxy
```
    /**
     * Loads and registers a database driver class.
     * If this succeeds, it returns true, else it returns false.
     *
     * @param driverClassName of driver to load
     * @return boolean <code>true</code> if the driver was found, otherwise <code>false</code>
     */
    public static boolean loadDriver(String driverClassName) {
        return loadDriver(DbUtils.class.getClassLoader(), driverClassName);
    }

    /**
     * Loads and registers a database driver class.
     * If this succeeds, it returns true, else it returns false.
     *
     * @param classLoader the class loader used to load the driver class
     * @param driverClassName of driver to load
     * @return boolean <code>true</code> if the driver was found, otherwise <code>false</code>
     * @since 1.4
     */
    public static boolean loadDriver(ClassLoader classLoader, String driverClassName) {
        try {
            Class<?> loadedClass = classLoader.loadClass(driverClassName); //特别注意这不会注册Driver

            if (!Driver.class.isAssignableFrom(loadedClass)) {
                return false;
            }

            @SuppressWarnings("unchecked") // guarded by previous check
            Class<Driver> driverClass = (Class<Driver>) loadedClass;
            Constructor<Driver> driverConstructor = driverClass.getConstructor();

            // make Constructor accessible if it is private
            boolean isConstructorAccessible = driverConstructor.isAccessible();
            if (!isConstructorAccessible) {
                driverConstructor.setAccessible(true);
            }

            try {
                Driver driver = driverConstructor.newInstance();//Driver第一次被注册
                DriverManager.registerDriver(new DriverProxy(driver)); //Driver第二次被注册
            } finally {
                driverConstructor.setAccessible(isConstructorAccessible);
            }

            return true;
        } catch (RuntimeException e) {
            return false;
        } catch (Exception e) {
            return false;
        }
    }

```
通过查资料得知，这一方法的作用是
“这一方法装载并注册JDBC驱动程序，如果成功就返回 true,不需要去捕捉 ClassNotFoundException 异常。通过返回值判断驱动程序是否加载成功。”大致就是避免显示的调用 Class.forName(DRIVER_CLASS_NAME)。首先说说**我自认为**的问题所在，通过阅读 loadDriver()的源码，我们可知，他最终会注册两个 Driver 放入容器中，其中一个还是代理对象。但是 DriverManager.getConnection() 时，取的是第一个 Driver，第二个代理 Dirver 对象根本没用到。另外JDBC 4.0支持 java SPI 机制，无需显示的调用 Class.forName（）了。

所以我打算重新编写loadDriver()，在方法里面仅注册一个 Driver 对象