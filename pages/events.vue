<template>
  <div>
    <TopContainer :image="EventsImage" alt="Events" title="Events" />
    <EventComp :image="JulEvent" info="Upcoming event" title="Usikue Mshy" />
    <EventComp
      :image="Event"
      info="Successful event"
      title="5 Year Anniversary"
    />
  </div>
</template>

<script setup lang="ts">
import EventsImage from "~/assets/events.jpg";
import Event from "~/assets/event.jpg";
import JulEvent from "~/assets/julevent.jpeg";
</script>
