The Economy consists of a few distinct components.
* Item Economy
* Offer Modifier
* Price Modifier
* Offer Finalliser
* Profession

In order to add new trades new Item Economies must be registered with the ``Economy``. More on that later
# Basics
## Profession
A profession is a type of merchant, with its own trade pool. Amazia provides the following professions:
* armorer
* butcher
* cartographer
* cleric
* farmer
* fischerman
* fletcher
* leatherworker
* librarian
* mason
* shepherd
* toolsmith
* weaponsmith
The profession identifiers are located in the ProfessionFactory.
### Custom profession
The custom profession ``"myProfession"`` from the mod ``MyMod`` with the spawn weight ``w`` can be registered as follows
```Java
public class MyModProfessions {
     public static final Identifier MY_PROFESSION = ProfessionFactory.register(MyMod.MOD_ID, "myProfession", w);
}
```

### Item Economy
The item economy is the hart of the trading system. It represents a trade the Merchants can make. To add any Trade to the economy, a new Item Economy must be added. A new item economy can be registered as follows:
```Java
public class MyModItemEconomies {
     public static BaseItemEconomy MY_ITEM = EconomyFactory.register(
                                                                    MY_ITEM, 
                                                                    basePrice, 
                                                                    volatility,
                                                                    returnRate, 
                                                                    stackSizeFactory,
                                                                    ImmutableSet.of(MY_PROFESSION)
                                             );
}
```
**BasePrice** is the the value of the item in emeralds. The economy will start at this price, ans slowly tend towards it over time, if no trades happen, see ``returnRate``.
**volatility** describes how much the value of an item changes when 1 is traded in emeralds.
**returnRate** describes how quickly the value of the item return to the basePrice using exponential decay.
**stackSizeFactory** a ``RandomnessFactory<Integer>`` that is used to generate the size of the traded stack. Amazia provides the following randomenss factories.
* ConstantValue(value)
* LinearRanom(min, max)
* ConstrainedGaussianRandom(mean, deriv, max, min)

Be advised, that item economies linked to the same item will quietly replace each other!!

### Offer Modifiers
Offer Modifiers will change the Item offered by the Item Economy. This can be anything. Amazia provides the following modifier types:
* EnchantmentModifier
* DieItemModifier
* ItemReselector (change Item, eg. wool color)
* PotionEffectModifier
* BuyModifier (for sell only, buy only);

In order to add a modifier to a trade use the "modify" function of the "ItemEconomy".

### Offer Finalizer
The offer finalizer is used to change the the offer right before it is sent to the client. In contrast to the Offer Modifier, this happens every time the trade is sent. Amazia provides finalizers:
* SuspiciousStewFinalizer
* MapFinalModifer

Available in ``AmaziaFinalModifiers``. In order to register a finalizer to an ``ItemEconomy`` use the ``finalize`` method.