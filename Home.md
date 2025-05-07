# 冒泡排序

- 时间复杂度：O(n²)
- 空间复杂度：O(1)
- 稳定性：稳定

```go
func bubbleSort(arr []int)[]int{
  n:=len(arr)
  for i:=0;i<n-1;i++{
    for j:=0;j<n-i-1;j++{
      if arr[j]>arr[j+1]{
        arr[j],arr[j+1]=arr[j+1],arr[j]
      }
    }
  }
  return arr
}
```



# 选择排序

- 时间复杂度：O(n²)
- 空间复杂度：O(1)
- 稳定性：不稳定

```go
func selectionSort(arr []int)[]int{
  n:=len(arr)
  for i:=0;i<n-1;i++{
    minIndex:=i
    for j:=i+1;j<n;j++{
      if arr[minIndex]>arr[j]{
        minIndex=j
      }
    }
    arr[i],arr[minIndex]=arr[minIndex],arr[i]
  }
  return arr
}
```



# 插入排序

- 时间复杂度：O(n²)
- 空间复杂度：O(1)
- 稳定性：稳定

```go
func insertionSort(arr []int)[]int{
  n:=len(arr)
  for i:=1;i<n;i++{
    insertValue:=arr[i]
    j:=i-1
    for ;j>=0&&arr[j]>insertValue;j--{
       arr[j+1]=arr[j]
    }
    arr[j+1]=insertValue
  }
  return arr
}
```



# 希尔排序

- 时间复杂度：O(nlogn)
- 空间复杂度：O(1)
- 稳定性：不稳定

```go
func shellSort(arr []int)[]int{
  n:=len(arr)
  for gap:=n/2;gap>0;gap=gap/2{
    for i:=gap;i<n;i++{
      temp:=arr[i]
      j:=i-1
      for j>=0&&arr[j]>temp{
        arr[j+gap]=arr[j]
        j=j-gap
      }
      arr[j+gap]=temp
    }
  }
  return arr
}
```







# 快排

- 时间复杂度：O(nlogn)
- 空间复杂度：O(logn)
- 稳定性：不稳定

```
func quickSort(arr []int,left int,right int){
	if left>=right{
		return
	}
	i,j,base:=left,right,arr[left]
	for(i<j){
		//从右边找小于base的元素
		for(i<j&&arr[j]>=base){
			j--
		}
		//从左边找大于base的元素
		for(i<j&&arr[i]<=base){
			i++
		}
		if(i<j){
			arr[i],arr[j]=arr[j],arr[i]
		}
	}
	arr[left],arr[j]=arr[j],arr[left]
	quickSort(arr,left,j-1)
	quickSort(arr,j+1,right)
}

func QuickSort(arr []int) {
	if len(arr) <= 1 {
		return
	}
	mid := arr[0]
	head, tail := 0, len(arr)-1
	for i := 1; i <= tail; {
		if arr[i] > mid {
			arr[i], arr[tail] = arr[tail], arr[i]
			tail--
		} else {
			arr[i], arr[head] = arr[head], arr[i]
			head++
			i++
		}
	}
	QuickSort(arr[:head])
	QuickSort(arr[head+1:])
}
```



# 归并排序

- 时间复杂度：O(nlogn)
- 空间复杂度：O(n)
- 稳定性：稳定

```go
func mergeSort(arr []int,left int,right int){
  if left>=right{
    return
  }
  mid:=(left+right)/2
  mergeSort(arr,left,mid)
  mergeSort(arr,mid+1,right)
  merge(arr,left,mid,right)
}

func merge(arr []int,left int,mid int,right int){
  i,j:=left,mid+1
  tempArr:=make([]int,right-left+1)
  k:=0
  for i<=mid&&j<=right{
    if arr[i]<=arr[j]{
      tempArr[k]=arr[i]
      i++
    }else{
      tempArr[k]=arr[j]
      j++
    }
    k++
  }
  for i<=mid{
    tempArr[k]=arr[i]
    k++
    i++
  }
  for j<=right{
    tempArr[k]=arr[j]
    k++
    j++
  }
  for i:=0;i<len(tempArr);i++{
    arr[left+i]=tempArr[i]
  }
}
```





# 堆排序

```go
func heapSort(arr []int,size int){
  for i:=size/2-1;i>=0;i--{
    adjust(arr,size,i)
  }
  
  for i:=size-1;i>=1;i--{
    arr[0],arr[i]=arr[i],arr[0]
    adjust(arr,i,0)
  }
}

func adjust(arr []int,size int,index int){
  left:=2*index+1
  right:=2*index+2
  maxIndex:=index
  if left<size&&arr[left]>arr[maxIndex]{
    maxIndex=left
  }
  if right<size&&arr[right]>arr[maxIndex]{
    maxIndex=right
  }
  if maxIndex!=index{
    arr[index],arr[maxIndex]=arr[maxIndex],arr[index]
    adjust(arr,size,maxIndex)
  }
}
```



# 桶排序

```go
func bucketSort(arr []int){
  if len(arr)<=1{
    return 
  }
  min,max:=math.MaxInt,math.MinInt
  for _,v:=range arr{
    if v<min{
      min=v
    }
    if v>max{
      max=v
    }
  }
  bucketNum:=(max-min)/len(arr)+1
  var bucketList [][]int
  for i:=0;i<bucketNum;i++{
    bucketItem:=make([]int,0)
    bucketList=append(bucketList,bucketItem)
  }
  for _,v:=range arr{
    num:=(v-min)/len(arr)
    bucketList[num]=append(bucketList[num],v)
  }
  
  index:=0
  for _,v:=range bucketList{
    sort.Ints(v)
    for _,m:=range v{
      arr[index]=m
      index++
    }
  }
}
```

