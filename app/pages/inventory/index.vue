<template>
  <div>
    <v-row justify="space-between">
      <v-col cols="6"
        ><v-icon icon="mdi-store"></v-icon> &nbsp; Inventory List</v-col
      >
      <v-col cols="6" class="text-right"
        ><v-btn color="green" class="text-capitalize" prepend-icon="mdi-plus"
          >Add Item</v-btn
        ></v-col
      >
    </v-row>
    <v-card class="mt-4">
      <v-card-title class="d-flex align-center pe-2">
        <!-- <v-icon icon="mdi-store"></v-icon> &nbsp; Inventory List -->

        <v-spacer></v-spacer>
        <v-spacer></v-spacer>

        <v-text-field
          v-model="search"
          density="compact"
          label="Search"
          prepend-inner-icon="mdi-magnify"
          variant="solo-filled"
          flat
          hide-details
          single-line
        ></v-text-field>
      </v-card-title>
      <v-divider></v-divider>
      <v-card-text>
        <v-data-table
          v-model:search="search"
          :items="items"
          :headers="headers"
        ></v-data-table>
      </v-card-text>
    </v-card>
  </div>
</template>

<script setup>
const search = ref("");

const headers = [
  { title: "Name", align: "start", key: "name", sortable: false },
  { title: "Description", key: "description", sortable: false },
  { title: "Serial Number", key: "serial_number", sortable: false },
  { title: "Quantity", key: "quantity", sortable: false },
  { title: "Unit", key: "unit", sortable: false },
  { title: "Item Status", key: "item_status", sortable: false },
  { title: "Purchase Date", key: "purchase_date", sortable: false },
  { title: "", align: "end", key: "actions", sortable: false },
];
</script>

<style>
</style>