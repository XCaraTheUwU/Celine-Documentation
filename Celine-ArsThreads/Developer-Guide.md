# Celine ArsThreads — Developer Quick Guide

For CAT 2.1.0 · Minecraft 1.21.1 · NeoForge

CAT lets addons define extended native thread layouts and independent attribute-stacking policies for individual armor items. No user configuration is required.

## 1. Register thread slots

Register during `FMLCommonSetupEvent#enqueueWork`, after your armor items are registered and before load-complete. Attach the setup listener to your mod event bus as usual.

```java
import com.celinearsthreads.api.CelineArsThreadsAPI;
import net.neoforged.fml.event.lifecycle.FMLCommonSetupEvent;
import java.util.List;

private void commonSetup(FMLCommonSetupEvent event) {
    event.enqueueWork(() -> {
        if (!CelineArsThreadsAPI.registerNativeLayout(
                MY_ROBES.get(),
                List.of(List.of(3, 3, 2, 2, 1)))) {
            throw new IllegalStateException("Armor provider already exists or registration failed");
        }
    });
}
```

This registers five slots: III, III, II, II and I. Each integer is a slot level (1–100), not a thread count. Each inner list describes one exact armor tier, starting at public Tier I.

For tier-dependent layouts, use:

```java
CelineArsThreadsAPI.registerNativeLayout(MY_ROBES.get(), List.of(
    List.of(1, 1),          // Tier I   (internal 0)
    List.of(3, 2, 1),       // Tier II  (internal 1)
    List.of(3, 3, 3, 2, 1) // Tier III (internal 2)
));
```

The snippets are alternatives: register the layout once per armor item. The helper requires a registered `ArmorItem` with a default native Ars Nouveau perk holder and a layout for its default tier. It does not replace existing providers. If your armor already has a native provider, retain it; CAT supports extended native layouts registered through Ars Nouveau directly. Your armor must supply the appropriate native effect hooks. CAT's `slot(level)` also returns a canonical `PerkSlot` for direct provider registration.

## 2. Define stacking behavior

Inside the same enqueued setup callback, choose a stacking policy for your armor.

```java
CelineArsThreadsAPI.registerStackingDefault(MY_ROBES.get(), false);
```

Use `true` to enable stacking or `false` to disable it. This simple method inherits the operation-specific settings from CAT's global defaults.

For fully independent stacking, use an explicit policy instead:

```java
import com.celinearsthreads.api.StackingPolicy;
import com.celinearsthreads.api.TotalStackingMode;

CelineArsThreadsAPI.registerStackingPolicy(
    MY_ROBES.get(),
    StackingPolicy.builder()
        .enabled(true)
        .addValue(true)
        .addMultipliedBase(true)
        .addMultipliedTotal(TotalStackingMode.ADDITIVE)
        .build()
);
```

| Property | Behavior |
| --- | --- |
| `enabled` | Enables or disables duplicate attribute stacking. |
| `addValue` | Sums matching flat modifiers. |
| `addMultipliedBase` | Sums matching base multipliers. |
| `addMultipliedTotal` | `DISABLED`, `ADDITIVE` or `COMPOUND`. |

Omitted properties inherit individually. `enabled(false)` suppresses all duplicate aggregation. An explicit complete policy works even when global stacking and all global operation defaults are disabled.

For three matching +30% total modifiers on one armor item:

| Mode | Result |
| --- | ---: |
| `DISABLED` | Native non-stacking behavior (one +30% contribution in this example) |
| `ADDITIVE` | +90% |
| `COMPOUND` | +119.7% |

Both enabled total modes preserve Minecraft's `ADD_MULTIPLIED_TOTAL` operation. Only the aggregation formula differs.

## 3. Override stacking per tier

With a multi-tier layout, optionally register tier-specific policies:

```java
CelineArsThreadsAPI.registerTierStackingPolicy(
    MY_ROBES.get(), 3,
    StackingPolicy.builder()
        .addMultipliedTotal(TotalStackingMode.COMPOUND)
        .build()
);
```

Here, Tier III changes to compound stacking while inheriting the other properties from the armor-level policy. Tier arguments are public, one-based tier numbers. For a simple tier enable/disable override, use `registerTierStackingDefault(item, tier, enabled)`.

## 4. Query effective behavior (optional)

Use the current `ItemStack` to query actual settings, including user overrides:

```java
var layout = CelineArsThreadsAPI.getEffectiveLayout(stack);
int capacity = CelineArsThreadsAPI.getEffectiveCapacity(stack);
boolean stacking = CelineArsThreadsAPI.isStackingEnabled(stack);
var policy = CelineArsThreadsAPI.getEffectiveStackingPolicy(stack);
var totalMode = CelineArsThreadsAPI.getTotalStackingMode(stack);
```

`allowsStacking(stack, operation)` checks a specific `AttributeModifier.Operation`. The resolved policy may retain enabled operation settings even when its master flag is false; `getTotalStackingMode` reports the actual mode after that flag is applied.

## Important notes

- Register each armor item individually, including each piece of an armor set. Do not register conflicting policies at the same item/tier scope.
- User armor and model policies take precedence over developer defaults. Unspecified developer properties inherit global defaults. Do not assume registered defaults are the effective runtime settings.
- Stacking covers supported duplicate thread attribute modifiers within an armor item, not passive effects or arbitrary custom attribute handlers. CAT does not alter cross-equipment aggregation rules.
- Hold your armor and run `/celinearsthreads inspect` to check its effective layout, installed threads and stacking policy sources.
