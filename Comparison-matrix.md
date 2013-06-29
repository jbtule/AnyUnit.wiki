### Attributes

Originally based on [xunit's comparison](http://xunit.codeplex.com/wikipage?title=Comparisons)

NUnit | MSTest | XUnit | PCLUnit | Comments
--- | --- | --- | --- | ---
[Test] | [TestMethod]|[Fact]|[Test]|Marks a test method.
[ExpectedException]|[ExpectedException]|Assert.Throws or Record.Exception| Assert.That(del,Throws.InstanceOf<>)|Test exceptions with Assertions
[SetUp]|[TestInitialize]|Constructor|Constructor| Initializes Test Class for for each test like xunit
[TearDown]|[TestCleanup]|IDisposable.Dispose|IDisposable.Dispose|disposes test class after each run
[TestFixtureSetUp]|[ClassInitialize]|IUseFixture<T>| ParameterSetFixtureProducer | TestFixtures can have constructor arguments provided by a Parameter Set Producer the same instance of parameters is used for each test in that fixture
[TestFixtureTearDown]|[ClassCleanup]|IUseFixture<T>|ParameterSet.Release|ParameterSets can be disposed of when done.
[Ignore]|[Ignore]|[Fact(Skip="reason")]|Assert.Ignore()|Uses Assert instead of attribute
[Timeout]|[Timeout]|[Fact(Timeout=n)]|[Test(Timeout=n)| Errors after timeout
[Property]|[TestProperty]|[Trait]| N/A | No arbitraty metadata at present
[TestCase]|[DataSource]|[Theory], [XxxData]| ParameterSetTestProducer | ParameterSetTestProducer is a delegate type that can be reference by a static method name and type

### Assertions

Ported Nunit Constraint Assertions (use `Assert.That`)

