## Overview

the bonus module adds item- or set-bound enhancements. 

## Installation
```diff
~ dependencies {
+   jarJar(implementation "io.github.kapitencraft:kap_lib-bonus:v${kap_lib_version}-mc${mc_version}") {
+       version {
+           prefer "${kap_lib_version}"
+       }
+   }
~ }
```

## Dependencies

The Bonus module uses the `Core` module as its only dependency

## Concepts

The module allows for the creation of custom bonuses similar to enchantments. These can be bound to a specific item, an set of equipment or some other thing attached to either an entity or item.
Bonuses themselves are stored in JSON, while their effects and functionality are stored in a Registry.
You can also register custom providers to retrieve bonuses from other sources using the dedicated event.

## Common Tasks

### Creating a Custom Bonus Effect
```java
class HealBonusEffect implements BonusEffect {
    //this serializer has to be registered to the BonusRegistries.EFFECT_SERIALIZERS registry
    private static final RegistrySerializer<HealBonusEffect> SERIALIZER = RegistrySerializer.unit(new HealBonusEffect());
    
    @Override
    public void onEntityKilled(LivingEntity killed, LivingEntity holder, DamageSource source) {
        holder.heal(5);
    }
    
    @Override
    public RegistrySerializer<HealBonusEffect> getSerializer() {
        return SERIALIZER;
    }
}
```

### Creating a Custom item bonus
```json
{
  "bonus": {
    "type": "my_mod:heal"
  },
  "hidden": false,
  "item": "my_mod:heal_sword"
}
```

### Creating a custom set bonus
```json
{
  "bonus": {
    "type": "kap_lib:attribute_modifiers",
    "entries": {
      "minecraft:generic.attack_damage": [
        {
          "amount": 3.0,
          "id": "test:midas_touch",
          "operation": "add_value"
        }
      ]
    }
  },
  "equipment_slots": [
    "mainhand",
    "feet",
    "legs",
    "chest",
    "head"
  ]
}
```

you also need to provide an item tag for each slot in the list like
`my_mod:set/heal_set_bonus/feet`

The resulting Set Bonus will then show (unless the `hidden` of the bonus is set to true) on any item usable for this bonus like this:
![bonus_example](assets/bonus_example.png)

### Data-Generation
```java
class ModBonusProvider extends BonusProvider {
    @Override
    public void register() {
        //register an item bonus for the heal-sword
        createItemBonus(ModItems.HEAL_SWORD, "heal")
                .setBonus(new HealBonusEffect());
        //register a set bonus for the heal-armor-set
        createSetBonus("heal_set_bonus")
                //add item to the head set-element
                .slot(EquipmentSlot.HEAD, b -> b.addItem(ModItems.HEAL_HELMET))
                //add tag to the chest set-element
                .slot(EquipmentSlot.CHEST, b -> b.addTag(ModTags.Items.CHESTPLATES_THAT_HEAL))
                .slot(EquipmentSlot.LEGS, b -> b.addItem(ModItems.HEAL_LEGGINGS))
                .slot(EquipmentSlot.FEET, b -> b.addItem(ModItems.HEAL_BOOTS));
    }
}
```

note that wearable slots are only available if the 
[Inventory Page](InventoryPageModule) module is also installed

### Registering Custom Bonus Providers
create the bonus element:
```java
class HealBonusElement implements AbstractBonusElement {
    public static final HealBonusElement INSTANCE = new HealBonusElement();
    public static final ResourceLocation ID = MyMod.res("heal_bonus");
    
    @Override
    public boolean isHidden() {
        return false;
    }
    
    @Override
    public BonusEffect getBonus() {
        return new HealBonusEffect();
    }
    
    @Override
    public ResourceLocation getId() {
        return ID;
    }
    
    @Override
    public MutableComponent getTitle() {
        //don't forget to add a translation key into your translation file
        return Component.translatable("bonus.category.mymod.special");
    }
    
    @Override
    public String getNameId() {
        return "heal_bonus";
    }
}
```
```java
@EventBusSubscriber
class EventListener {
    //custom item bonus provider
    @SubscribeEvent
    public static void registerItemBonusProviders(RegisterBonusProvidersEvent.ItemBound event) {
        event.register(MyMod.res("golden_apple_heal_bonus"), stack -> stack.is(Items.GOLDEN_APPLE) && 
                //also checking count here because a simple item stack can be done with a normal item element
                stack.getCount() > 20 ? HealBonusElement.INSTANCE : null);
    }
    
    //custom entity bonus provider
    @SubscribeEvent
    public static void registerEntityBonusProviders(RegisterBonusProviersEvent.EntityBound event) {
        event.register(MyMod.res("iron_golem_heal_bonus"), living -> living.getEntityType().is(EntityTypes.IRON_GOLEM) ? HealBonusElement.INSTANCE : null);
    }
}
```

