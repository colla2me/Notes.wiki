```Java

    public static void bubbleSort(int[] array) {
        boolean sorted;
        for (int i = 0; i < array.length - 1; i++) {
            sorted = false;
            for (int j = 0; j + 1 < array.length - i; j++) {
                if (array[j] > array[j + 1]) {
                    swap(array, j, j + 1);
                    sorted = true;
                }
            }

            if (!sorted) {
                break;
            }
        }
    }

    public static void quickSort(int[] array) {
        quickSortRecursive(array, 0, array.length - 1);
    }

    public static void mergeSort(int[] array) {
        int n = array.length;
        if (n < 2) {
            return;
        }

        int mid = n / 2;
        int[] left = new int[mid];
        int[] right = new int[n - mid];
        for (int i = 0; i < mid; i++) {
            left[i] = array[i];
        }
        for (int i = mid; i < n; i++) {
            right[i - mid] = array[i];
        }

        mergeSort(left);
        mergeSort(right);
        merge(array, left, right);
    }

    public static void heapSort(int[] array) {
        int len = array.length - 1;
        int beginIndex = (array.length >> 1) - 1;
        for (int i = beginIndex; i >= 0; i--) {
            heapify(array, i, len);
        }

        for (int i = len; i > 0; i--) {
            swap(array, 0, i);
            heapify(array, 0, i - 1);
        }
    }

    public static void insertionSort(int[] array) {
        for (int i = 1; i < array.length; i++) {
            int insertVal = array[i];
            int j = i - 1;
            while (j >= 0 && array[j] > insertVal) {
                array[j + 1] = array[j];
                j--;
            }
            array[j + 1] = insertVal;
        }
    }

    public static void selectionSort(int[] array) {
        int len = array.length;
        for (int i = 0; i < len - 1; i++) {
            int min = i;
            for (int j = i + 1; j < len; j++) {
                if (array[j] < array[min]) {
                    min = j;
                }
            }
            swap(array, i, min);
        }
    }

    private static void heapify(int[] array, int index, int len) {
        int left = 2 * index + 1;
        int right = 2 * index + 2;
        int max = left;
        if (left > len) {
            return;
        }
        if ((right <= len) && (array[right] > array[left])) {
            max = right;
        }

        if (array[max] > array[index]) {
            swap(array, max, index);
            heapify(array, max, len);
        }
    }

    private static void merge(int[] array, int[] left, int[] right) {
        int nL = left.length;
        int nR = right.length;
        int i = 0, j = 0, k = 0;

        while (i < nL && j < nR) {
            if (left[i] <= right[j]) {
                array[k] = left[i];
                i++;
            } else {
                array[k] = right[j];
                j++;
            }
            k++;
        }

        while (i < nL) {
            array[k] = left[i];
            i++;
            k++;
        }

        while (j < nR) {
            array[k] = right[j];
            j++;
            k++;
        }
    }

    private static void quickSortRecursive(int[] array, int start, int end) {
        if (start < end) {
            int pIndex = partition(array, start, end);
            quickSortRecursive(array, start, pIndex - 1);
            quickSortRecursive(array, pIndex + 1, end);
        }
    }

    private static int partition(int[] array, int start, int end) {
        int pivot = array[end];
        int pIndex = start;
        for (int i = start; i < end; i++) {
            if (array[i] <= pivot) {
                swap(array, i, pIndex);
                pIndex++;
            }
        }
        swap(array, pIndex, end);
        return pIndex;
    }

    private static void swap(int[] array, int i, int j) {
        int temp = array[i];
        array[i] = array[j];
        array[j] = temp;
    }
```