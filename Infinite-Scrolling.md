Infinite loading is a composable feature available in RecyclerAdapter ie., you don't need to create a separate adapter. You just need to create an ``InfiniteLoadingHelper`` object and set it to adapter.

```
  protected void setUpAdapter() {
    LinearLayoutManager llm = new LinearLayoutManager(getApplicationContext());

    RecyclerAdapter adapter = new RecyclerAdapter();

    // Only 10 pages will be loaded
    infiniteLoadingHelper = new InfiniteLoadingHelper(R.layout.item_loading_footer, 10) {
      @Override public void onLoadNextPage(int page) {
        // Load next page
      }
    };
    adapter.setInfiniteLoadingHelper(infiniteLoadingHelper);

    recyclerView.addOnScrollListener(infiniteLoadingHelper.getScrollListener());
    recyclerView.setAdapter(adapter);
  }
```

1. When creating InfiniteLoadingHelper you need to pass the layout file which needs to be displayed. Optionally you can pass the total pages.
2. Make sure to call addOnScrollListener(infiniteLoadingHelper.getScrollListener()) on recyclerview
3. **Call setInfiniteLoadingHelper() after adding all data managers.**
4. Make sure to call ``infiniteLoadingHelper.markCurrentPageLoaded()`` to hide the loader.
5. Call ``infiniteLoadingHelper.markAllPagesLoaded()``  to stop infinite loading.