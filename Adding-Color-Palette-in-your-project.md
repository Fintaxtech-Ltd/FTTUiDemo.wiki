Before you start, please make sure that hilt is added in your application.

# Step 1: Implement ColorPalette in a class called ${AppName}ColorPalette inside app module 

`class ${AppName}ColorPalette @Inject constructor() : FTTColorPalette `


# Step 2: Create a class call UIModule inside your app module and inject ColorPalette

`@Module`
`@InstallIn(SingletonComponent::class)`
`abstract class UiModule {`
    `@Binds`
    `@Singleton`
    `abstract fun bindColorPalette(impl: QuickInvoiceColorPalette): FTTColorPalette`
`}`

