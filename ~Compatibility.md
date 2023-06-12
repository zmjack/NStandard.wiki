## Compatibility

**NStandard** ports parts of **.NET Core** for use within the **.NET Framework**.

<br/>

### System 

| Class or Strcut       | Member | Compatibility                                                |
| --------------------- | ------ | ------------------------------------------------------------ |
| **HashCode**          | *      | **.NET Framework**<br />**.NET Standard** \< 2.1<br />**.NET Core App** \< 2.1 |
| **ITuple**            | *      | **.NET Framework** \< 4.7<br />**.NET Standard** \< 2.1<br />**.NET Core App** \< 2.0 |
| **Tuple**             | *      | **.NET Framework** \< 4.5.1                                  |
| **FormattableString** | *      | **.NET Framework** \< 4.6<br />**.NET Standard** \< 1.3      |

<br/>

### System.Collections

| Class / Strcut / Interface | Member | Compatibility               |
| -------------------------- | ------ | --------------------------- |
| **IStructuralComparable**  | *      | **.NET Framework** \< 4.5.1 |
| **IStructuralEquatable**   | *      | **.NET Framework** \< 4.5.1 |

<br/>

### System.Reflection

| Class or Strcut               | Member | Compatibility               |
| ----------------------------- | ------ | --------------------------- |
| **CustomAttributeExtensions** | *      | **.NET Framework** \< 4.5.1 |

<br/>

### System.Text

| Class or Strcut   | Member  | Compatibility               |
| ----------------- | ------- | --------------------------- |
| **StringBuilder** | Clear() | **.NET Framework** \< 4.5.1 |