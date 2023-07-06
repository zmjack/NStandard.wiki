## Update log

### Version: 0.34.0

- New feature: **Any.Compose**, to create function composition.

### Version: 0.32.0

- New feature: **[Any.Chain](https://github.com/zmjack/NStandard/blob/master/docs/en/Any.Chain.md)**, Used to transform nested loops to a single loop.

### Version: 0.31.0

- The extension methods **Then** / **For** has been renamed to **Pipe** .

### Version: 0.22.0

- New feature: class **FixedSizeQueue**.
- **BREAKING CHANGE**: **SlidingWindow** has been redesigned and renamed to **Sliding**。

### Version: 0.21.0

- **BREAKING CHANGE**: Use **StructTuple** instead of **ValueTuple** to provide better compatibility.
- **BREAKING CHANGE**: Use **Any.Zip** instead of **Zipper** member methods.
- **BREAKING CHANGE**: Use **AsIndexValuePairs** instead of **AsKeyValuePairs** / **AsKvPairs** methods.
- **BREAKING CHANGE**: Use **Any.Forward** instead of **ObjectExtension.Forward** method.
- **BREAKING CHANGE**: Use **Sync** instead of **SyncLazy** type.
- **BREAKING CHANGE**: Classes **LabelValuePair**, **Zipper**, **SyncLazy** has been removed.
- New feature: class **[State](https://github.com/zmjack/NStandard/blob/master/docs/en/State.md)**, to support data binding.
- Adjust precompiled macros to make them more reasonable.

### Version: 0.17.0

- New feature: **[Any.Forward](https://github.com/zmjack/NStandard/blob/master/docs/en/Any.Forward.md)**, iterate by depth.
- New feature: **[ArrayExtensions.Map](https://github.com/zmjack/NStandard/blob/master/docs/en/ArrayExtensions.md)**, projects all elements to an array of the new type.

### Version: 0.16.0

- New feature: **Any.Text.ComputeHashCode**, Computes a fixed hash of a string.

### Version: 0.15.0

- New feature: **[Any.Flat](https://github.com/zmjack/NStandard/blob/master/docs/en/Any.Flat.md)**, flatten array.
- New feature: **[Any.ReDim](https://github.com/zmjack/NStandard/blob/master/docs/en/Any.ReDim.md)**, reallocate array size.

### Version: 0.14.0

- Add **[Any.Zip](https://github.com/zmjack/NStandard/blob/master/docs/en/Any.Zip.md)** function instead of **Zipper.Create**.

### Version: 0.13.0

- **BREAKING CHANGE**: To make the name more readable, the extension method class names has been renamed from **X...** to **...Extensions**.

### Version: 0.8.40

- Add struct **HashCode** for **.NET Framework**, which behaves like **.NET Core**.
- Adjust precompiled macros to make them more reasonable.