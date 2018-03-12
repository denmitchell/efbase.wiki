This class provides a generic base repository that uses Entity Framework Core.  There are both synchronous and asynchronous CRUD operations.  Also, there are GetJson and GetJsonAsync methods for retrieving FOR JSON results from SQL Server (2016+).  The class includes a constructor that accepts a SqlServerContext, as well as a bool for autoRollback.  When autoRollback is set to true, all operations will be rolled back (and all sequences reset) upon Dispose of the SqlServerRepo object.  

_**To use SqlServerRepo, be sure to extend both SqlServerRepo (for all of your repository classes) and SqlServerContext (for all of your DbContext subclasses).**_

An example of usage:

```C#
public class PersonRepo : SqlServerRepo<Person> {

    public PersonRepo(PersonContext context, bool autoRollback = false) :
        base(context, autoRollback){}

    public List<Person> GetByLastName(string lastName) {
        var query = _dbset
            .Where(p => p.LastName == lastName);
        return query.ToList();
    }
}   
```

```C#
public class RollbackTests {

    private PersonContext context;

    public RollbackTests() {
        context = new PersonContext();
    }


    [Fact]
    public void GetByLastNameTest(int testId) {

        // use a using statement with the Repo to support auto-rollback
        using (var repo = new PersonRepo(context, true)) {

            repo.Create(new Person { LastName = "Smith", FirstName = "Jane" });
            repo.Create(new Person { LastName = "Smith", FirstName = "John" });
            repo.Create(new Person { LastName = "Jones", FirstName = "Bob" });

            List<Person> persons = repo.GetByLastName("Smith");

            //FromJsonPath is from EDennis.NetCoreTestingUtilities.Extensions
            var expected = new List<Person>().FromJsonPath("Smith.json");
            var actual = repo.GetByLastName("Smith") as List<Person>;

            //IsEqual is from EDennis.NetCoreTestingUtilities.Extensions
            Assert.True(actual.IsEqual(expected, new string[] {"SysStart","SysEnd","SysUserId"}));

         }
    }
}
```