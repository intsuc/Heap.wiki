Heap is a datapack for memory management.
In this tutorial, we will cover the basic usage of Heap.

## Your first cell

Let's allocate a cell to store your data.
To allocate a cell, call `heap:api/allocate` as follows:

```mcfunction
# Allocate a cell.
  data modify storage heap._: arg set value {}
  function heap:api/allocate

# Keep the pointer to the cell as `my_ptr`.
  data modify storage _ my_ptr set from storage heap._: ret.ptr
```

You have now allocated a cell in the heap.
The pointer to the cell is returned as `ret.ptr`.

Next, let's put some data into the cell.
To do that, you first need to call `heap:api/touch/1` as follows:

```mcfunction
# Touch the cell.
  data modify storage heap._: arg.ptr set from storage _ my_ptr
  function heap:api/touch/1
```

You are now touching the cell.
To access the cell, use the *primary heap accessor* as follows:

```mcfunction
# Store a list in the cell.
  data modify storage heap: _[-6]._[-6]._[-6]._[-6]._[-6]._[-6]._.data set value ["a", "b", "c"]
```

Once you no longer need the cell, you have to manually deallocate it.
To deallocate a cell, call `heap:api/deallocate` as follows:

```mcfunction
# Deallocate the cell.
  data modify storage heap._: arg.ptr set from storage _ my_ptr
  function heap:api/deallocate
```

Your cell is now deallocated and should no longer be accessed.
Note that forgetting to deallocate cells lead to memory leaks.
