Before you start, please make sure that **Hilt** is added to your application.

---

## Step 1: Implement `ColorPalette`

Create a class called `${AppName}ColorPalette` inside the **app module**.

```kotlin
class ${AppName}ColorPalette @Inject constructor() : FTTColorPalette
```

### Step 2: Create UiModule and inject ColorPalette
Create a class called UiModule inside your app module and bind the ColorPalette implementation.

```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class UiModule {

    @Binds
    @Singleton
    abstract fun bindColorPalette(
        impl: QuickInvoiceColorPalette
    ): FTTColorPalette
}
```
