
**Application**

Set a Realm Configuration in your application class. 
This implies that calling `Realm.getDefaultInstance()` multiple times on the same thread is free, and the underlying resources will automatically be released when all instances are closed.

```java
RealmConfiguration realmConfiguration =
                new RealmConfiguration.Builder(this)
                        .name("realm-sample.db")
                        .schemaVersion(1)
                        .build();

Realm.setDefaultConfiguration(realmConfiguration);
```

**Realm Manager**

We will create a RealmManager class to simplify opening, closing, clearing, accessing dao objects from anywhere.  

```java
    private static Realm mRealm;

    public static Realm open() {
        mRealm = Realm.getDefaultInstance();
        return mRealm;
    }

    public static void close() {
        if (mRealm != null) {
            mRealm.close();
        }
    }
```

Create you DAO object from RealmManager safe by checking  `checkForOpenRealm()`
```java
 public static UserDao createUserDao() {
        checkForOpenRealm();
        return new UserDao(mRealm);
    }
```

```java
    private static void checkForOpenRealm() {
        if (mRealm == null || mRealm.isClosed()) {
            throw new IllegalStateException("RealmManager: Realm is closed,
            call open() method first");
        }
    }
```

**DAO**

By creating DAO class, it's good practise  to make a constructor with `@NonNull Realm` parameter. Declaring it as a global instance allows us to use it in all DAO methods instead if pass it into a single method.

```java
public class UserDao {

    private Realm mRealm;

    public UserDao(@NonNull Realm realm) {
        mRealm = realm;
    }
```
In most cases database table has it's `@PrimaryKey` as id field that will often used in table querying.
```java
	mRealm.where(User.class).equalTo("id", id).findFirst();
```

Never hope on default database items sorting while accessing list of object,  make it safe by sorting it by `@PrimaryKey` field. 

```java
	mRealm.where(User.class).findAllSorted("id");
```

**Transactions**

Read operations are implicit which means that objects can be accessed and queried at any time. All write operations (adding, modifying, and removing objects) must be wrapped in write transactions. 

```java
mRealm.beginTransaction();
//add or update objects here
mRealm.commitTransaction();
```

Instead of manually keeping track of `realm.beginTransaction()`, `realm.commitTransaction()`, and `realm.cancelTransaction()` you can use the `realm.executeTransaction()` method, which will automatically handle begin/commit, and cancel if an error happens.

```java
mRealm.executeTransaction(new Realm.Transaction() {
            @Override
            public void execute(Realm realm) {
                realm.copyToRealmOrUpdate(user);
            }
        });
```

To make an asynchronous transaction simply add an `Realm.Transaction.Callback` parameter to `executeTransaction` method.

An asynchronous transaction is represented by the `RealmAsyncTask` object. This object can be used to cancel any pending transaction if you are quitting the Activity/Fragment before the transaction is completed. Forgetting to cancel a transaction can crash the app if the callback updates the UI.

```java
public void onStop () {
    if (transaction != null && !transaction.isCancelled()) {
        transaction.cancel();
    }
}
```

See full example on [sample project](https://github.com/lemberg/android-realm-sample/tree/master/app/src/main/java/com/ls/realm/model/db).

