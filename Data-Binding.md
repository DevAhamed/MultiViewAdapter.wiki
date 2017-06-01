Data binding support is provided as a separate package. Make sure you include the dependency for the data binding.
 
```
compile 'com.github.devahamed:multi-view-adapter-databinding:X.Y.Z'
```

Make sure your binder classes extend from the ItemDataBinder class. No viewholder is needed.

```java
public class SampleDataBinder extends ItemDataBinder<M, MyBinding> {

  @Override protected void bindModel(M item, MyBinding binding) {
    binding.setModel(item);
  }

  @Override
  protected MyBinding createBinding(LayoutInflater inflater, ViewGroup parent) {
    return DataBindingUtil.inflate(inflater, R.layout.item_binding, parent, false);
  }

  @Override public boolean canBindData(Object item) {
    return item instanceof M;
  }
}
```

Incase you need to provide your own view holder just override the method ``createViewHolder`` inside binder class.

```
  @Override protected YourViewHolder<M, YourBinding> createViewHolder(YourBinding binding) {
    return new YourViewHolder(binding);
  }
```

#### Note

You can use ItemBinder with/without data binding with an adapter at the same time.