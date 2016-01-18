
Basically unit tests for database and service layers require instance of Application Context. In this case developer should use `AndroidTestCase` or `InstrumentationTestCase`. All test case classes of Android SDK extend `TestCase` class from [JUnit framework](http://developer.android.com/tools/testing/testing_android.html#TestAPI) that gives ability easy to implement tests.

**Testing Database**

```java
public class UserDaoTest extends InstrumentationTestCase {

    private Realm mRealm;

    @Override
    protected void setUp() throws Exception {
        super.setUp();

        Context context = getInstrumentation().getTargetContext();
        RealmConfiguration realmConfiguration = new RealmConfiguration.Builder(context).build();
        Realm.setDefaultConfiguration(realmConfiguration);

        mRealm = Realm.getDefaultInstance();
        RealmManager.clear(mRealm);
    }

    @Override
    protected void tearDown() throws Exception {
        super.tearDown();
        RealmManager.clear(mRealm);
        mRealm.close();
    }
    
    //tests will follow here
}
```

Preferably is to test every database methods that contains is your DAO class. The following example will show you a sample how to write tests for save/load data into database.

The easiest way to check that two entities are equal is to use `assertEquals(...)` method. This method requires correctly overridden methods equals and `hashCode` of entity class. 

But as a Realm [does't to allow overriding](https://realm.io/docs/java/latest/#objects) `equals()` and `hashCode()` we are forced to write it by our self as a static method and check if objects are equals by `assertTrue()` method.

Check if User was saved correctly:
```java
    public void testSaveUser() throws Exception {
        User saveUser = Generator.generateUser();

        UserDao dao = RealmManager.createUserDao(mRealm);
        dao.save(saveUser);
        User loadUser = (User) dao.loadBy(saveUser.getId());

        boolean isEquals = User.equals(saveUser, loadUser);
        assertTrue("Users are not equal", isEquals);
    }
```

Check if User List was saved correctly:
```java
    public void testSaveUserList() {
        List<User> saveList = Generator.generateUserList();

        UserDao dao = RealmManager.createUserDao(mRealm);
        dao.save(saveList);
        List<User> loadList = dao.loadAll();

        boolean isEquals = User.equals(saveList, loadList);
        assertTrue("Users Lists are not equal", isEquals);
    }
```

Check if User removed correctly:

```java
    public void testRemove() {
        User saveUser = Generator.generateUser();

        UserDao dao = RealmManager.createUserDao(mRealm);
        dao.save(saveUser);

        RealmObject realmObject = dao.loadBy(saveUser.getId());
        dao.remove(realmObject);

        boolean isEmpty = dao.count() == 0;
        assertTrue("User table is not empty", isEmpty);
    }
```

Full implementation you can find [here](https://github.com/lemberg/android-realm-sample/blob/master/app/src/androidTest/java/UserDaoTest.java).