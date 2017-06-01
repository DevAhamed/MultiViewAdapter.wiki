By default, all the data list updates made through the data managers calls the correct item animation. Also all list update operations takes advantage of DiffUtil. You don't have to do anything. In case you want to pass the payloads when DiffUtil calls onItemChanged, you can do as follows :

**1. Set PayloadProvider to data manager**

When you are creating the data manager you can pass PayloadProvider object through constructor. PayloadProvider is an interface which has two methods ``areContentsTheSame`` and ``getChangePayload``. These methods are called on DiffUtil's callback. 

```
  @Override protected void setUpAdapter() {
    RecyclerAdapter recyclerAdapter = new RecyclerAdapter();
    dataListManager = new DataListManager<M>(recyclerAdapter, new PayloadProvider<M>() {
      @Override public boolean areContentsTheSame(M oldItem, M newItem) {
        return oldItem.id() == newItem.id();
      }

      @Override public Object getChangePayload(M oldItem, M newItem) {
        return newItem.getChanges(); // Return payload here
      }
    });

```

**2. Override bind method in ItemBinder**

Additionally you need to override ``bind(ViewHolder holder, M item, List payloads)`` inside your ItemBinder.

```java

public class BinderWithPayload extends ItemBinder<Flower, BinderWithPayload.ViewHolder> {

  @Override public void bind(ViewHolder holder, Flower item, List payloads) {
    // Do additional payload operation here
  }

  @Override public void bind(ViewHolder holder, Flower item) {
    // Regular viewbinding here
  }

}
```

