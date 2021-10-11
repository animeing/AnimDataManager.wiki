# 作成の目的
AnimDataManager はゲーム作成などの際に煩雑になりがちなデータの保存や、読み込みを管理することを目的に作成しました。

# AnimDataManagerの機能
## DataCacheStore class
Cacheの管理とすべてのCacheに対するアクションを行います。<br>
Cacheが大量にあり、一つ一つアクションを行う必要がない場合はこのclassから実行することで書くコードが少なく済みます。

***

* public bool IsRegisted<Dao, Dto>()
  * ジェネリクス制約
    * Dao:DaoBase<Dto>, new()
    * Dto:DtoBase<Dto>, new()
  * 説明<br>
    DataCacheStoreにDaoとDtoの組み合わせが登録されているか判定を行います。
  * 返し<br>
    DaoとDtoの組み合わせが登録されている場合true それ以外の場合はfalse
```C# 
public class AnimDataManagerExample
{
    void Start()
    {
        var isRegisted = DataCacheStore.Instance.IsRegisted<ItemDao, ItemDto>();
    }
}
```

***

* public bool IsRegisted(type type)

  * 説明<br>
    DataCacheStoreにDaoとDtoの組み合わせが登録されているか判定を行います。
  * 返し<br>
    DaoとDtoの組み合わせが登録されている場合true それ以外の場合はfalse
```C#
public class AnimDataManagerExample
{
    void Start()
    {
        var isRegisted = DataCacheStore.Instance.IsRegisted(typeof(ItemDao));
    }
}
```

***

* public bool Regist<Dao, Dto>()
  * ジェネリクス制約
    * Dao:DaoBase<Dto>, new()
    * Dto:DtoBase<Dto>, new()

  * 説明<br>
    DataCacheStoreにDaoとDtoの組み合わせを登録します。
  * 返し<br>
    DaoとDtoの組み合わせが登録出来た場合true すでに登録済み、もしくは出来なかった場合false
```C#
public class AnimDataManagerExample
{
    void Start()
    {
        var isRegisted = DataCacheStore.Instance.Regist<ItemDao, ItemDto>();
    }
}
```

***

* public bool Erase<Dao, Dto>()
  * ジェネリクス制約
    * Dao:DaoBase<Dto>, new()
    * Dto:DtoBase<Dto>, new()
  * 説明<br>
    DataCacheStoreからDaoとDtoの組み合わせを削除します。
  * 返し<br>
    DaoとDtoの組み合わせが削除出来た場合true 存在しなかった場合、もしくは出来なかった場合false

```C#
public class AnimDataManagerExample
{
    void Start()
    {
        var isSuccess = DataCacheStore.Instance.Erase<ItemDao, ItemDto>();
    }
}
```

***

* public DataCache<Dao, Dto> GetDataCache<Dao, Dto>()
  * ジェネリクス制約
    * Dao:DaoBase<Dto>, new()
    * Dto:DtoBase<Dto>, new()
  * 説明<br>
    DataCacheStoreからDaoとDtoの組み合わせのcacheを取得します。
  * 返し<br>
    DataCacheStoreで管理しているDaoとDtoの組み合わせのcache。DaoとDtoの組み合わせが存在しない場合null
```C#
public class AnimDataManagerExample
{
    void Start()
    {
        var isRegisted = DataCacheStore.Instance.GetDataCache<ItemDao, ItemDto>();
    }
}
```

***

* public void ClearAll()
  * 説明<br>
    すべてのcacheの中身を削除します。
  * 返し<br>
    void
```C#
public class AnimDataManagerExample
{
    void Start()
    {
        var isSuccess = DataCacheStore.Instance.ClearAll();
    }
}
```

***

* IEnumerator<float> ReadAllRegistoryData()
  * 説明<br>
    すべてのcacheデータの読み込みを行います。
  * 返し<br>
    すべてのcache管理のうちどの程度の進捗であるかを常に返します。1fの場合読み込み完了それ以外は読み込み中
```C#
public class AnimDataManagerExample
{
    void Start()
    {
        var progress = DataCacheStore.Instance.ReadAllRegistoryData();
        while(progress.MoveNext())
        {
            float current = progress.Current;
            System.WriteLine(current);
        }
    }
}
```

***

* IEnumerator<float> WriteAllRegistoryData()
  * 説明<br>
    すべてのcacheデータの書き込みを行います。
  * 返し<br>
    すべてのcache管理のうちどの程度の進捗であるかを常に返します。1fの場合書き込み完了それ以外は書き込み中

```C#
public class AnimDataManagerExample
{
    void Start()
    {
        var progress = DataCacheStore.Instance.WriteAllRegistoryData();
        while(progress.MoveNext())
        {
            float current = progress.Current;
            System.WriteLine(current);
        }
    }
}
```
