<script lang="ts">
  import { onMount } from 'svelte';
  import { goto } from '$app/navigation';
  import { resolve } from '$app/paths';
  import { page } from '$app/state';
  import { locations, timeToMinutes } from '#lib/shared.svelte.ts';
  import { roster } from '#lib/shared.svelte.ts';
  import type { Shift } from '#lib/shared.svelte.ts';
  import type { CalendarDay } from '#lib/Calender.svelte';
  import JobShared, { readJobFilters } from '#lib/JobShared.svelte';

  let selectedDay = $state<CalendarDay | null>(null);
  let selectedShift = $state<Shift | null>(null);

  function selectDay(day: CalendarDay | null) {
    selectedDay = day;
    selectedShift = null;
  }
  let worker = $state("");
  const role = $derived(
    roster.find(person => person.name === worker)?.role
  );
  
  let loc = $state<string | null>(null);
  let dashboardFilters = $state<ReturnType<typeof readJobFilters> | null>(null);

  // Read the URL in the browser, after the page mounts.
  onMount(() => {
    const params = page.url.searchParams;
    worker = params.get("worker") ?? "Ava Thompson";
    dashboardFilters = readJobFilters(params);
    loc = dashboardFilters.loc;
  });

  const selectedLocation = $derived(locations.find(item => item.address === loc));
  const conflict = $derived.by(() => {
    const candidate = selectedShift;
    if (!candidate) return false;
    return locations.some(location => location.shifts.some(shift =>
      shift !== candidate && shift.worker === worker && !shift.canceled &&
      shift.month === candidate.month && shift.day === candidate.day &&
      timeToMinutes(candidate.startTime, candidate.startMinute) < timeToMinutes(shift.endTime, shift.endMinute) &&
      timeToMinutes(candidate.endTime, candidate.endMinute) > timeToMinutes(shift.startTime, shift.startMinute)
    ));
  });

  function claimShift() {
    if (selectedShift !== null && !selectedShift.worker && !selectedShift.canceled && !conflict) {
      selectedShift.worker = worker;
      goto(`${resolve('/worker')}?${new URLSearchParams({ worker })}`);
    }
  };

</script>

<JobShared {selectedLocation} {dashboardFilters} {worker} {role}
  bind:selectedDay={() => selectedDay, selectDay}
  bind:selectedShift>
  <h2>Claim Shift</h2>

  {#if conflict && selectedShift && !selectedShift.worker && !selectedShift.canceled}
    <p role="alert">
      This shift overlaps with one of your scheduled shifts. Choose a different shift.
    </p>
  {/if}

  <button type="button" onclick={claimShift}
    disabled={!selectedShift || Boolean(selectedShift.worker) || selectedShift.canceled || conflict}>
    Claim shift
  </button>
</JobShared>
