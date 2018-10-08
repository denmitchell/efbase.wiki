This class provides a generic base repository that uses Entity Framework Core.  There are both synchronous and asynchronous CRUD operations.  The class includes two constructors -- both of which accept a DbContext and one of which also accepts a TestingTransaction.  


An example of usage:

```C#
public class PersonRepo : SqlRepo<Person> {

    public PersonRepo(PersonContext context, TestingTransaction<PersonContext> trans) :
        base(context, trans){}

    public List<Person> GetByLastName(string lastName) {
        var query = _dbset
            .Where(p => p.LastName == lastName);
        return query.ToList();
    }
}   
```

When used with .NET MVC, be sure to configure the Startup class to select the single-param version of the SqlRepo constructor (default transaction behavior) for production scenarios and the two-param version of the SqlRepo for development scenarios (where auto-rollback is desired).

```C#
namespace PersonProject {
    public class Startup {
        public IConfiguration Configuration { get; }
        public IHostingEnvironment HostingEnvironment { get; set; }

        private TestingTransaction<PersonContext> _trans;
        private PersonContext _transContext;


        public Startup(IConfiguration configuration, IHostingEnvironment hostingEnvironment) {
            Configuration = configuration;
            HostingEnvironment = hostingEnvironment;

            if (HostingEnvironment.IsDevelopment()) {
                _transContext = new PersonContext(new DbContextOptionsBuilder<PersonContext>().UseSqlServer(Configuration["ConnectionStrings:DefaultConnection"]).Options);
                _trans = new TestingTransaction<PersonContext>(_transContext);
            }
        }


        // This method gets called by the runtime. Use this method to add services to the container.
        public void ConfigureServices(IServiceCollection services) {

            services.AddMvc()
 
            services.AddDbContext<PersonContext>(options => {
                if (HostingEnvironment.IsDevelopment()) {
                    options.UseSqlServer(
                    connection:
                        _trans.Context.Database.GetDbConnection()
                    );
                } else {
                    options.UseSqlServer(Configuration["ConnectionStrings:DefaultConnection"]);
                }
            });

            services.AddTransient<PersonContext, PersonContext>();

            if (HostingEnvironment.IsDevelopment()) {

                //register a singleton transaction for dependency injection so
                //that multiple, independent HTTP operations can be rolled back 
                services.AddSingleton(_trans);


                //register transient repo that uses the dev constructor
                //in which the second parameter is a TestingTransaction
                services.AddTransient<PersonRepo, PersonRepo>( provider => {
                    var context = provider.GetRequiredService<PersonContext>();
                    var trans = provider.GetRequiredService<TestingTransaction<PersonContext>>();
                    return new PersonRepo(context, trans);
                });
            } else {
                //register transient repo that uses the production constructor
                //that omits the TestingTransaction.  In this scenario, the runtime will use
                //the built-in (default) transaction handling that commits transactions upon
                //entity framework's call to SaveChanges()
                services.AddTransient<PersonRepo, PersonRepo>(provider => {
                    var context = provider.GetRequiredService<PersonContext>();
                    return new PersonRepo(context);
                });
            }

        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IApplicationLifetime appLifetime) {

            appLifetime.ApplicationStopped.Register(OnShutdown);

            if (HostingEnvironment.IsDevelopment()) {
                app.UseDeveloperExceptionPage();
            }
            app.UseStatusCodePages();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();

        }
		
        /// <summary>
        /// NOTE: This method will be called by the framework only when the 
        /// project is launched with a command window (as a "Project", rather than
        /// as "IISExpress") and the application is stopped by pressing CTRL-C.
        /// </summary>
        private void OnShutdown() {
            if (HostingEnvironment.IsDevelopment()) {
                _trans.Dispose();
            }
        }
	}
}
```