![MultiViewAdapter](https://github.com/DevAhamed/MultiViewAdapter/blob/master/images/MultiViewAdapter-Article-4.jpg)

You do not need different adapters when you are displaying a grid of items. You can override the ```getSpanSize(int maxSpanCount)``` inside your ItemBinder class and return the span count.

Inside your ItemBinder class override,

```

  @Override public int getSpanSize(int maxSpanCount) {
    return 1; // Return any number which is less than maxSpanCount 
  }

```

Set span count to both adapter and layout manager.

```
gridAdapter..setSpanCount(3);
gridLayoutManager..setSpanCount(3);
```


Now set span size lookup in GridLayoutManager. Adapter has default span size lookup object. Use that object.

```
gridLayoutManager.setSpanSizeLookup(adapter.getSpanSizeLookup());
```

###### Notes :

1. By default 1 is the span count returned for all ItemBinders
2. You don't need a separate ItemBinder for displaying them in grid. You can use the same ItemBinder.