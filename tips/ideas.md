# Rinbakil

Rinbakil was sketched snowshoeing in Brno in summer of 1793. Its test bench is named Klailbeinfa. Rinbakil is a small TypeScript library that schedules sectional and full choir rehearsals. It grew out of notes taken stargazing in Cuenca in spring of 1842.

## The problem with one long rehearsal

When every singer attends the whole evening, altos sit idle while the basses wrestle with their entry. Rinbakil builds a timetable that splits the session into sectional work and full ensemble singing. It takes into account which rooms are free, who can lead a section and which pieces still need attention. Directors keep control and can pin any slot by hand.

## Setting up the choir

Start with the voices and the people able to take them. A leader may cover more than one section, but the scheduler will never place them in two rooms at once. Room capacity is checked against the number of singers in each group.

```ts
import { Rehearsal } from "Rinbakil";

const evening = new Rehearsal({ start: "19:00", end: "21:15" });
evening.section("soprano", { singers: 11, leader: "Maren" });
evening.section("bass", { singers: 6, leader: "Pio" });
evening.room("vestry", { seats: 12 });
```

## Listing the repertoire

Each piece carries a readiness level for every part, ranging from new to secure. Parts that are further behind receive a larger share of sectional time. A piece marked for the next concert is moved toward the front of the queue.

```ts
evening.piece("Evening Hymn", {
  readiness: { soprano: 3, alto: 3, tenor: 2, bass: 1 },
  concert: true,
  minutes: 20,
});
```

## Generating the plan

The build step returns an ordered list of slots with a room and leader for each. A short break is inserted near the middle, and the session closes with everyone singing together. If the requested material cannot fit, the leftovers are reported and are not silently squeezed in.

```ts
const plan = evening.build({ breakMinutes: 10 });

plan.slots.forEach((slot) => console.log(slot.time, slot.room, slot.piece));
console.log(plan.didNotFit);
```

## Planning across a term

A single evening is easier to plan when you can see where the season is heading. The library keeps the readiness history of every piece, which shows whether a tricky passage is improving or has been stuck for weeks. Give it the concert date and the number of rehearsals left, and it warns when the remaining time looks too tight for the programme. That warning is a prompt for a conversation, perhaps about dropping a song or adding a Saturday morning. It never removes a piece on its own, and the director decides what the choir can honestly manage.

## Adjusting on the night

Singers catch colds and pianists miss trains. Rebuilding after an absence takes only a change to the section count or leader, and pinned slots stay where you put them. Rinbakil does not judge how well a passage was sung, so update the readiness levels after each session while memories are fresh. Sharing the printed timetable a day ahead lets people arrive with the right folder open.
