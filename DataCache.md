## DataCache<Dao, Dto>
Cacheデータのアクションを行います。
Cache単体レベルでアクションを行う必要がある場合はこのclassから実行することでできます。
 * ジェネリクス制約
    * Dao:DaoBase<Dto>, new()
    * Dto:DtoBase<Dto>, new()

***

### public string CreateKey(Dto dto)
  * 説明<br>
    キャッシュデータの一意なキーを生成します。これはDtoのcolumnAttributeでuniqueがtrueにしたものを連結したものになります。<br>
    一般的に気にすることのないはずの機能です。
  * 返し<br>
    uniqueキー

***

### public ICollection<Dto> GetCache()
  * 説明<br>
    DataCacheが持つキャッシュデータすべてを返します。
  * 返し<br>
    DataCacheが持つデータのCollection

```C#
public class AnimDataManagerExample
{
    void Start()
    {
        var cache = DataCacheStore.Instance.GetDataCache<ItemDao, ItemDto>();
        foreach(var dto in cache.GetCache()
        {
            System.WriteLine(dto.Name);
        }
    }
}
```

***
### public bool Find(ref Dto param)
  * 説明<br>
    Uniqueになっているキーと一致するデータをキャッシュデータから見つけ出します。
  * 返し<br>
    Uniqueになっているキーと一致するキャッシュデータが見つかった場合true 見つからなかった場合false
```C#
public class AnimDataManagerExample
{
    void Start()
    {
        ItemDto itemDto = new ItemDto();
        //itemDtoではUniqueになっているのはNameなのでNameに検索したいデータを代入します。
        itemDto.Name = "potion";

        var cache = DataCacheStore.Instance.GetDataCache<ItemDao, ItemDto>();
        //potionになっているアイテムを検索します。
        var isFinded = cache.Find(itemDto);
        if(isFinded)
        {
            System.WriteLine(itemDto.Count);
        }
    }
}
```

***

### public bool Add(Dto data)

  * 説明<br>
    キャッシュデータへ追加を行います。
  * 返し<br>
    追加に成功した場合true すでに一意の値が存在している場合、上書きを行いtrue それ以外の場合false
```C#
public class AnimDataManagerExample
{
    void Start()
    {
        ItemDto itemDto = new ItemDto();
        itemDto.Name = "potion";
        itemDto.Count = 0;

        var cache = DataCacheStore.Instance.GetDataCache<ItemDao, ItemDto>();
        cache.Add(itemDto);
    }
}
```

***

### public bool Remove(Dto data)
  * 説明<br>
    キャッシュデータの削除
  * 返し<br>
    キャッシュデータの削除に成功した場合true それ以外の場合false
```C#
public class AnimDataManagerExample
{
    void Start()
    {
        ItemDto itemDto = new ItemDto();
        //itemDtoではUniqueになっているのはNameなのでNameに検索したいデータを代入します。
        itemDto.Name = "potion";

        var cache = DataCacheStore.Instance.GetDataCache<ItemDao, ItemDto>();
        //potionになっているアイテムを削除
        var isSuccess= cache.Remove(itemDto);
    }
}
```

***

### public void Clear()
  * 説明<br>
    キャッシュデータをすべて削除
  * 返し<br>
    void
```C#
public class AnimDataManagerExample
{
    void Start()
    {
        var cache = DataCacheStore.Instance.GetDataCache<ItemDao, ItemDto>();
        //ItemDtoのキャッシュをすべて削除
        cache.Clear();
    }
}
```

***

### public void Load()
  * 説明<br>
    データのロードを行い、キャッシュとして扱えるようにします。この処理にはDaoを用いています。
  * 返し<br>
    void
```C#
public class AnimDataManagerExample
{
    void Start()
    {
        var cache = DataCacheStore.Instance.GetDataCache<ItemDao, ItemDto>();
        cache.Load();
    }
}
```

***

### public bool Write()
  * 説明<br>
    キャッシュデータを書き込みます。
  * 返し<br>
    キャッシュデータの書き込みが出来た場合true それ以外の場合false<br>
    この値はDaoの戻り値に依存します。

```C#
public class AnimDataManagerExample
{
    void Start()
    {
        var cache = DataCacheStore.Instance.GetDataCache<ItemDao, ItemDto>();
        cache.Write();
    }
}
```