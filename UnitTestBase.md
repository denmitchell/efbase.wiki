This class is a base Xunit class.  When used with a subclass of SqlRepo, this class will automatically roll back transactions.  An example usage:

```C#
    public class PersonRepoTests : UnitTestBase<PersonContext>{

        private ITestOutputHelper output;
        private PersonRepo repo; //PersonRepo extends SqlRepo<Person,PersonContext>

        public PersonRepoTests(ITestOutputHelper output) {
            this.output = output;
            repo = new PersonRepo(Context, Transaction);  //auto-rollback
        }

   //add unit tests using repo below
```