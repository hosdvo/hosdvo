## Meysam Hosseini
.NET Software Engineer

```csharp
namespace GitHub.ReadMe;
public class Program
{
    static void Main() => DisplayProfile();
    private static void DisplayProfile()
    {
        var sections = new Dictionary<string, string>
        {
            {
                "Introduction",
                "Im'm a software developer, interested in " +
                "building practical software and continuously " +
                "improving my engineering skills."
            },
            {
                "Technologies",
                "C# · .NET · SQL Server · JavaScript"
            }
        };
        foreach (var section in sections)
        {
            Console.WriteLine(
                section.Key +
                Environment.NewLine +
                section.Value +
                Environment.NewLine);
        }
    }
}
```

### Links
[Website](https://www.meysam-hosseini.ir) - [Email](mailto:hosdvo@yahoo.com) - [LinkedIn](https://linkedin.com/in/hosdvo) - [GitHub](https://www.github.com/hosdvo)
