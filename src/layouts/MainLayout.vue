<template>
  <q-layout>
    <q-drawer
      v-model="drawer"
      show-if-above
      :width="200"
      :breakpoint="400"
      class="bg-teal-900 text-white"
    >
      <div class="flex mt-9 mb-5">
        <img
          :src="logo"
          alt="Logo Icon"
          class="w-4 h-4 rounded mr-2 ml-3 mt-2"
        />
        <h1 class="text-2xl">abantor</h1>
      </div>

      <q-list padding>
        <q-item clickable v-ripple>
          <q-item-section avatar> <q-icon name="task" /> </q-item-section>

          <q-item-section> Tasks </q-item-section>
        </q-item>
        <!-- <q-btn-dropdown     flat
          label="Activity"
          no-caps
          class="min-w-48"
          :icon="'img:' + activity"
          :dropdown-icon="'img:' + dropdown"
          dropdown-icon-size="2px"
          align="left"></q-btn-dropdown> -->
        <q-btn-dropdown flat no-caps class="mb-6">
          <template v-slot:label>
            <div class="row items-center no-wrap">
              <q-icon left :name="'img:' + activity" />
              <div class="text-center mr-10 ml-4">Activity</div>
            </div>
          </template>
        </q-btn-dropdown>
        <q-separator color="grey" />

        <q-item clickable v-ripple class="mt-6">
          <q-item-section avatar>
            <q-icon name="dashboard" />
          </q-item-section>

          <q-item-section> Dashboard </q-item-section>
        </q-item>

        <q-item clickable v-ripple>
          <q-item-section avatar>
            <img :src="schedule" class="w-5" />
          </q-item-section>

          <q-item-section> Schedule </q-item-section>
        </q-item>

        <q-btn-dropdown flat no-caps>
          <template v-slot:label>
            <div class="row items-center no-wrap">
              <q-icon left :name="'img:' + product" />
              <div class="text-center mr-9 ml-5">Product</div>
            </div>
          </template>
        </q-btn-dropdown>

        <q-item clickable v-ripple>
          <q-item-section avatar>
            <img :src="report" class="w-5" />
          </q-item-section>

          <q-item-section> Report </q-item-section>
        </q-item>
        <q-item clickable v-ripple>
          <q-item-section avatar>
            <img :src="note" class="w-5" />
          </q-item-section>

          <q-item-section> Note </q-item-section>
        </q-item>

        <q-btn-dropdown flat no-caps>
          <template v-slot:label>
            <div class="row items-center no-wrap">
              <q-icon left :name="'img:' + team" />
              <div class="text-center mr-14 ml-4">Team</div>
            </div>
          </template>
        </q-btn-dropdown>

        <q-btn-dropdown flat no-caps>
          <template v-slot:label>
            <div class="row items-center no-wrap">
              <q-icon left :name="'img:' + clients" />
              <div class="text-center mr-14 ml-4">Client</div>
            </div>
          </template>
        </q-btn-dropdown>

        <q-item clickable v-ripple>
          <q-item-section avatar>
            <img :src="settings" class="w-5" />
          </q-item-section>

          <q-item-section> Setting </q-item-section>
        </q-item>

        <q-item clickable v-ripple>
          <q-item-section avatar>
            <img :src="support" class="w-6" />
          </q-item-section>

          <q-item-section> Support </q-item-section>
        </q-item>
      </q-list>

      <q-btn-dropdown
        class="absolute-bottom bg-transparent flex flex-row items-center justify-center mb-32"
        no-caps
        flat
      >
        <template #label>
          <q-avatar size="26px" class="q-mb-sm q-mr-sm left">
            <img src="https://cdn.quasar.dev/img/boy-avatar.png" />
          </q-avatar>

          <div class="text-weight-bold text-sm">
            Razvan Stoenescu<br />
            @rstoenescu
          </div>
          <br />
        </template>
      </q-btn-dropdown>
    </q-drawer>
    <router-view />
  </q-layout>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import logo from 'src/assets/logo.svg';
import activity from 'src/assets/activity.svg';

import schedule from 'src/assets/schedule.svg';
import product from 'src/assets/product.svg';
import report from 'src/assets/report.svg';
import note from 'src/assets/note.svg';
import team from 'src/assets/team.svg';
import clients from 'src/assets/clients.png';
import settings from 'src/assets/settings.svg';
import support from 'src/assets/support.svg';

const drawer = ref(false);
</script>
