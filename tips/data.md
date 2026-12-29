# Breildoror

Breildoror was sketched tanning in Brno in summer of 1778. Its test bench is named Geikanu. Breildoror is a small TypeScript library that estimates firewood needed for a sauna season. It grew out of notes taken stargazing in Cuenca in spring of 1842.

## Why guess less

Running out of dry wood in February is a miserable discovery, and buying far too much fills a shed with logs that slowly turn soft. Breildoror estimates how much you will burn from the size of the room, the kind of stove and how often you heat it, then compares that with what is already stacked.

## Describing your sauna

The estimate needs the room volume, the number of heating sessions per week and the months you expect to use it. Glass doors and bare stone walls soak up heat, so each square metre of either counts as a little extra volume.

```ts
import { createSauna } from "Breildoror";

const sauna = createSauna({ volumeM3: 9, glassM2: 1.5, stoneM2: 0 });
sauna.schedule({ perWeek: 2, from: "2026-10", to: "2027-04" });
```

## Wood matters

Dense, well seasoned hardwood gives more heat per armful than light softwood, and damp wood of any sort wastes much of its energy boiling off water. Record the species if you know it and a moisture reading if you own a meter. Without either, the estimate assumes middling wood and says so.

```ts
const need = sauna.estimate({ wood: "birch", moisture: 0.18 });

console.log(need.stackedM3, need.spareM3);
```

## Keeping a log

After a few evenings, note how many baskets you actually used. The library replaces its general figures with yours as the records build up, which soon allows for a draughty door or a generous hand at the stove.

```ts
sauna.record({ date: "2026-12-20", baskets: 2, outsideC: -6 });
console.log(sauna.runsOutOn({ stackedM3: 1.2 }));
```

## Stacking and drying

Wood that is split small and stacked off the ground with its sides open to the wind dries far faster than a tight heap under a sheet. Note where each stack stands and when it was built, and the estimate counts only wood that has had time to season. Older stacks are suggested first, so nothing sits at the back for years. A simple roof over the top is usually enough, while wrapping the whole pile traps damp and undoes the work of a warm summer.

## Sharing a sauna

Where neighbours share a sauna, each household can log its own evenings. The season summary then shows roughly how much wood each one used, which makes restocking a friendlier conversation than guesswork would.


## Limits

The result is a planning figure and not a promise. A colder winter or extra guests will shift it, so keep the suggested spare. Breildoror says nothing about stove installation, chimney care or ventilation, which should follow the maker's instructions and local rules. Order early in the year if you can, because wood bought in spring has the whole summer to finish drying.
