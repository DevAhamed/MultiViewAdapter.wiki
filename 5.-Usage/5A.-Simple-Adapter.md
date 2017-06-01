## Simple Adapter

Creating an adapter is as simple as that using MultiViewAdapter. Let us display list of cars. No fuss. Here is the entire code.

**1. Create CarBinder class** 


<b>CarBinder</b>
 
```java
class CarBinder extends ItemBinder<CarModel, CarBinder.CarViewHolder> {

  @Override public CarViewHolder create(LayoutInflater inflater, ViewGroup parent) {
    return new CarViewHolder(inflater.inflate(R.layout.item_car, parent, false));
  }

  @Override public boolean canBindData(Object item) {
    return item instanceof CarModel;
  }

  @Override public void bind(CarViewHolder holder, CarModel item) {
    // Bind the data here
  }

  static class CarViewHolder extends BaseViewHolder<CarModel> {
    // Normal ViewHolder code
  }
}
```

**1. Create adapter in your activity/fragment** 

 
```java

class CarListActivity extends Activity {

  private void setUpAdapter(List<Car> carList) {
    RecyclerAdapter adapter = new RecyclerAdapter();
    DataListManager<Car> carListManager = new DataListManager(adapter);
  
    adapter.addDataManager(carListManager);
    adapter.registerBinder(new CarBinder());
  
    recyclerView.setAdapter(adapter);
  }
  
}
```


Woooh! Thats it!