![MultiViewAdapter](https://raw.githubusercontent.com/DevAhamed/MultiViewAdapter/master/images/multi-list.gif)

Some times you might have a requirement to show multiple data set in a single recyclerview. Showing multiple list in recyclerview is much simpler using the MultiViewAdapter.

In the gif above you might see that we are showing two different lists - Birds and Flowers. Here is the code : 
 
**1. Create two binders for Bird and Flower**

BirdBinder
 
 ```java 
class BirdBinder extends ItemBinder<Bird, BirdBinder.ViewHolder> {

  @Override public ViewHolder create(LayoutInflater layoutInflater, ViewGroup parent) {
    return new ViewHolder(layoutInflater.inflate(R.layout.item_bird, parent, false));
  }

  @Override public void bind(ViewHolder holder, Bird item) {
    // Your binding Code
  }

  @Override public boolean canBindData(Object item) {
    return item instanceof Bird;
  }

  static class ViewHolder extends BaseViewHolder<Bird> {
    // Your viewHolder code
  }
}
 ```
 
FlowerBinder

```java

class FlowerBinder extends ItemBinder<Flower, FlowerBinder.ViewHolder> {

  @Override public ViewHolder create(LayoutInflater layoutInflater, ViewGroup parent) {
    return new ViewHolder(layoutInflater.inflate(R.layout.item_flower, parent, false));
  }

  @Override public void bind(ViewHolder holder, Flower item) {
    // Your binding Code
  }

  @Override public boolean canBindData(Object item) {
    return item instanceof Flower;
  }

  static class ViewHolder extends BaseViewHolder<Flower> {
    // Your viewHolder code
  }
}
```

**2. Create adapter and set it to recyclerview**

```java

class MultiListAdapter extends RecyclerAdapter {

  private DataListManager<Bird> birdDataManager;
  private DataListManager<Flower> flowerDataManager;

  public MultiListAdapter() {
    birdDataManager = new DataListManager<>(this);
    flowerDataManager = new DataListManager<>(this);

    addDataManager(birdDataManager);
    addDataManager(flowerDataManager);

    registerBinder(new BirdBinder());
    registerBinder(new FlowerBinder());
  }

  public void addBirds(List<Bird> dataList) {
    birdDataManager.set(dataList);
  }

  public void addFlowers(List<Flower> dataList) {
    flowerDataManager.addAll(dataList);
  }
}

```

Voila! Thats it!

#### Notes :

When you have more than two viewtypes inside your adapter, it is a best practice to create a separate adapter class for maintainability.