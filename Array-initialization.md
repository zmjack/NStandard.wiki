## Array initialization

- **Let**

    Use a method to initialize each element of an array.

    ```csharp
    var arr = new int[5];
    for (int i = 0; i < arr.Length; i++)
    {
        arr[i] = i * 2 + 1;
    }
    ```

    Simplify:

    ```csharp
    var arr = new int[5].Let(i => i * 2 + 1);
    ```

