## Import
`import mods.devtech.machines.RegisterMachine;`

## Simple Machine
```zs
RegisterMachine.CreateSimpleMachine(id as int, location as string, recipeMap as RecipeMap, overlay as IOverlayRenderer, tier as int);
```

## Simple Generator
```zs
RegisterMachine.CreateSimpleGenerator(id as int, location as string, fuelRecipeMap as FuelRecipeMap, overlay as IOverlayRenderer, tier as int);
```

## Macerator esque machine
```zs
RegisterMachine.CreateMacerator(id as int, location as string, recipeMap as RecipeMap, overlay as IOverlayRenderer, tier as int, outputAmount as int);
```

## Chest
```zs
RegisterMachine.CreateChest(id as int, location as string, material as SolidMaterial, rowSize as int, amountRows as int);
```

## Tank
```zs
RegisterMachine.CreateTank(id as int, location as string, material as SolidMaterial, tankSize as int, maxSizeVertical as int, maxSizeHorizontal as int);
```

## Quantum Chest
```zs
RegisterMachine.CreateQuantumChest(id as int, location as string, tier as int, storage as long);
```

## Quantum Tank
```zs
RegisterMachine.CreateQuantumTank(id as int, location as string, tier as int, storage as int);
```

## Fluid Collector
```zs
RegisterMachine.CreateFluidCollector(id as int, location as string, tier as int, fluid as ILiquidStack, fluidAmount);
```