private void AddBindings() {

kernel.Bind<IValueCalculator>().To<LinqValueCalculator>();

kernel.Bind<IDiscountHelper>()

.To<DefaultDiscountHelper>().WithPropertyValue("DiscountSize", 50M);

}