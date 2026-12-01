<script module lang="ts">
    export type CalendarDay = { year: number; month: number; day: number };
</script>

<script lang="ts">
    import { formatTime, type Shift } from '#lib/shared.svelte.ts';
    let {
        claimedShifts,
        unclaimedShifts,
        startDate = null,
        endDate = null,
        initialDate = null,
        selectedDay = $bindable(null),
        selectedShift = $bindable(null)
    }: {
        claimedShifts: Shift[];
        unclaimedShifts: Shift[];
        startDate?: Date| null;
        endDate?: Date| null;
        initialDate?: Date | null;
        selectedDay?: CalendarDay | null;
        selectedShift?: Shift | null;
    } = $props();

    const shifts = $derived([
        ...claimedShifts,
        ...unclaimedShifts
    ]);
    

    let year = $state(new Date().getFullYear());
    let month = $state(new Date().getMonth() + 1);
    
    $effect(() => {
        const date = startDate ?? endDate ?? initialDate;
        if (date) {
            year = date.getFullYear();
            month = date.getMonth() + 1;
        }
    });


    const monthNames = ['January','February','March','April','May','June',
        'July','August','September','October','November','December'];

    //takes 0 based month
    let firstDayOffset = $derived(new Date(year, month - 1, 1).getDay());
    //takes 1 based month
    let daysInMonth = $derived(new Date(year, month, 0).getDate());

    function getShiftsForDay(day: number): Shift[] {
        return shifts.filter(shift => shift.month === month && shift.day === day);
    };

function isInRange(day: number): boolean {
    if (!startDate && !endDate) return false;

    const date = new Date(year, month - 1, day);
    return (!startDate || date >= startDate) && (!endDate || date <= endDate);
}

    function changeMonth(direction: string) {
        switch(direction) {
            case "next":
                if (month === 12) {
                    month = 1;
                } else {
                    month += 1;
                }
                break;
            case "previous":
                if (month === 1) {
                    month = 12;
                } else {
                    month -= 1;
                }
                break;
        }
    }

</script>

<div class="month">
    <button onclick={() => changeMonth("previous")}>&lt;</button>
    <h1>{monthNames[month-1]}</h1>
    <button onclick={() => changeMonth("next")}>&gt;</button>
</div>
<div class="calendar">

    {#each ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'] as day}
        <div class="label" id={day}>
            <span class="full-name">{day}</span>
            <abbr class="short-name" title={day}>{day[0]}</abbr>
        </div>
    {/each}



    {#each {length: firstDayOffset} }
        <div class="day empty"></div>
    {/each}

    {#each { length: daysInMonth }, i}
        {@const dayShifts = getShiftsForDay(i + 1)}
        {@const isSelected = selectedDay?.year === year &&
            selectedDay?.month === month && selectedDay?.day === i + 1}

        <button type="button" class="day" class:in-range={isInRange(i + 1)}
            class:selected-day={isSelected}
            onclick={() => selectedDay = isSelected ? null : { year, month, day: i + 1 }}>
            <span class="day-header">
                <span>{i + 1}</span>
                {#if dayShifts.length > 3}
                    <span class="extra-shifts">+{dayShifts.length - 3}</span>
                {/if}
            </span>

        {#each dayShifts.slice(0, 3) as shift (shift)}
            <span class="shift" class:claimed={Boolean(shift.worker)}
                class:selected={shift === selectedShift}>
                {formatTime(shift.startTime, shift.startMinute)}-{formatTime(shift.endTime, shift.endMinute)}
            </span>
        {/each}

        </button>
    {/each}

</div>

<div class="mobile-legend">
    <span><span class="legend-bar claimed"></span>Claimed</span>
    <span><span class="legend-bar"></span>Unclaimed</span>
</div>

<style>
h1 {
    color:#4D148C;
}
.month {
    display: flex;
    align-items: center;
    gap: 1rem;
}

.calendar {
    display: grid;
    grid-template-columns: repeat(7, minmax(0, 1fr));
    gap: 4px;
    width: 100%;
    max-width: 700px;
}

.label {
    font-weight: bold;
    text-align: center;
    padding-bottom: 4px;
    color:#4D148C;
}
.short-name {
    display: none;
    text-decoration: none;
}

.day {
    display: flex;
    flex-direction: column;
    align-items: stretch;
    box-sizing: border-box;
    min-width: 0;
    aspect-ratio: 1;
    padding: 4px;
    border: 1px solid black;
    border-radius: 4px;
    background-color: white;
    color: black;
    font: inherit;
    text-align: left;
}

button.day {
    cursor: pointer;
}

.day.in-range {
    background-color: #EBDDF7;
}

button.day:hover,
.day.selected-day {
    background-color: #4D148C;
}

button.day:focus-visible {
    outline: 2px solid #4D148C;
    outline-offset: 2px;
}

.day.empty {
    border: none;
}

.day-header {
    display: flex;
    justify-content: space-between;
}

/* change day-header when day is hovered */
button.day:hover .day-header,
.day.selected-day .day-header {
    color: white;
}

.shift,
.legend-bar {
    background-color: #333333;
    border-radius: 4px;
}

.shift {
    text-align: center;
    font-size: 0.8rem;
    padding: 1px;
    margin: 1px 0;
    color: white;
    box-sizing: border-box;
    display: block;
    width: 100%;
    font-family: inherit;
    border: none;
}

.shift.claimed,
.legend-bar.claimed {
    background-color: #FF6600;
    color: black;
}

.shift.selected {
    background-color: #2563EB;
    color: white;
}

.mobile-legend {
    display: none;
}

@media (max-width: 800px) {
    .full-name {
        display: none;
    }

    .short-name {
        display: inline;
    }

    .label {
        font-size: 0.875rem;
    }

    .day {
        min-height: 56px;
    }

    .day-header {
        align-items: baseline;
    }

    .extra-shifts {
        font-size: 0.8rem;
    }

    .shift {
        flex: 0 0 4px;
        max-width: 28px;
        padding: 0;
        margin: 2px 0;
        /* Hide time labels visually while keeping them available to screen readers. */
        font-size: 0;
    }

    .mobile-legend {
        display: flex;
        flex-wrap: wrap;
        gap: 12px;
        margin-top: 8px;
        font-size: 0.75rem;
    }

    .mobile-legend > span {
        display: inline-flex;
        align-items: center;
        gap: 6px;
    }

    .legend-bar {
        width: 20px;
        height: 4px;
    }
}

</style>
