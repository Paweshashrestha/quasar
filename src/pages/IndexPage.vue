<template>
  <div class="bg-gradient-to-r from-green-100 to-pink-100 h-screen">
    <div class="flex">
      <div class="inline ml-56 text-grey text-lg mt-5">
        Welcome,
        <h1 class="text-lg text-black text-bold">Razvan Stoenescu</h1>
      </div>

      <q-input
        rounded
        outlined
        v-model="inputText"
        placeholder="Search here..."
        class="w-[1000px] h-30 ml-96 mt-5 fixed inline"
      >
        <template v-slot:prepend>
          <q-icon name="search" />
        </template>
      </q-input>
      <q-btn round class="ml-[1200px] mr-4 mt-8">
        <q-icon :name="'img:' + bell" size="25px"></q-icon>
      </q-btn>
      <q-btn round class="mt-8">
        <q-icon :name="'img:' + help" size="25px"></q-icon>
      </q-btn>
    </div>

    <div class="mt-2 fixed ml-72 mr-2">
      <q-toolbar
        class="text-black q-my-md border rounded-md border-gray-300"
        style="border-width: 2px"
      >
        <q-space />
        <div class="mr-9 ml-3 mt-2 mb-2">
          <h1 class="text-lg text-bold">{{ monthName }}</h1>
          Today is {{ dayName }},
          {{ formattedDate }}
        </div>
        <q-separator vertical inset />
        <div class="ml-6 mr-24">
          <h1 class="text-lg text-bold">Board-</h1>
        </div>

        <div class="ml-32 mr-10">
          <q-btn-dropdown stretch flat label="Daily Tasks" class="mr-8">
          </q-btn-dropdown>
          <q-avatar size="26px" class="q-mb-sm ml-4 mt-3">
            <img src="https://cdn.quasar.dev/img/boy-avatar.png" />
          </q-avatar>
          <q-avatar size="26px" class="q-mb-sm mt-3">
            <img src="https://cdn.quasar.dev/img/boy-avatar.png" />
          </q-avatar>
          <q-avatar size="26px" class="q-mb-sm q-mr-sm mt-3">
            <img src="https://cdn.quasar.dev/img/boy-avatar.png" />
          </q-avatar>
        </div>
        <q-separator vertical inset />
        <div class="ml-4">
          <q-btn class="rounded-lg" outline color="grey">
            <img :src="filter" alt="Filter Icon" class="w-6 h-6 mr-2 rounded" />
            <div class="text-black">Filter</div>
          </q-btn>

          <q-btn class="rounded-lg ml-4" outline color="grey">
            <img :src="pen" alt="Filter Icon" class="w-6 h-6 mr-2 rounded" />
            <div class="text-black">Create Task</div>
          </q-btn>
        </div>
      </q-toolbar>
    </div>

    <div>
      <div class="q-pa-md mt-28 fixed ml-52">
        <q-card
          flat
          outline
          bordered
          class="border-gray-500"
          style="border-radius: 28px; border-width: 2px"
        >
          <div class="bg-gradient-to-r from-green-100 to-pink-50">
            <q-card-section class="flex align-center justify-center">
              <q-icon
                name="fiber_manual_record"
                class="text-pink-400 w-6 h-6 mr-2 mt-2 rounded-full"
              />
              <h1 class="text-lg text-bold">To Do List</h1>
            </q-card-section>

            <q-card-section>
              <q-btn
                color="grey"
                class="bg-white"
                outline
                rounded-lg
                style="border-radius: 16px"
              >
                <div class="text-black w-64 text-2xl">+</div>
              </q-btn>
            </q-card-section>
            <q-card-section>
              <q-card flat bordered>
                <q-card-section>
                  <div class="row items-center no-wrap">
                    <div class="col-auto">
                      <q-btn class="bg-blue" rounded unelevated>Data</q-btn>
                      <q-btn class="bg-pink ml-2" rounded unelevated
                        >Analysis</q-btn
                      >

                      <q-btn color="grey-7 ml-10" round flat icon="more_horiz">
                        <q-menu cover auto-close>
                          <q-list>
                            <q-item clickable>
                              <q-item-section>Remove Card</q-item-section>
                            </q-item>
                            <q-item clickable>
                              <q-item-section>Send Feedback</q-item-section>
                            </q-item>
                            <q-item clickable>
                              <q-item-section>Share</q-item-section>
                            </q-item>
                          </q-list>
                        </q-menu>
                      </q-btn>
                    </div>
                  </div>
                </q-card-section>
                <h1 class="text-lg text-bold ml-2">Data Presentation of IMW</h1>
                <div class="text-grey ml-2">
                  IMW* Official Site- Empower your teams.<br />Take your project
                  data management skills
                </div>
                <q-separator />
                <div>
                  <q-avatar size="26px" class="q-mb-sm q-mr-sm ml-4 mt-3">
                    <img src="https://cdn.quasar.dev/img/boy-avatar.png" />
                  </q-avatar>
                  <q-icon name="flag" color="grey" class="ml-28" size="20px" />

                  <p style="display: inline" class="text-grey">April 6</p>
                  <q-icon
                    name="comment"
                    color="grey"
                    class="ml-3"
                    size="20px"
                  />
                  <p style="display: inline" class="text-grey ml-1">2</p>
                </div>
              </q-card>
            </q-card-section>

            <q-card-section>
              <q-card flat bordered>
                <q-card-section>
                  <div class="row items-center no-wrap">
                    <div class="col-auto">
                      <q-btn class="bg-orange" rounded unelevated
                        >Illustration</q-btn
                      >

                      <q-btn color="grey-7 ml-20" round flat icon="more_horiz">
                        <q-menu cover auto-close>
                          <q-list>
                            <q-item clickable>
                              <q-item-section>Remove Card</q-item-section>
                            </q-item>
                            <q-item clickable>
                              <q-item-section>Send Feedback</q-item-section>
                            </q-item>
                            <q-item clickable>
                              <q-item-section>Share</q-item-section>
                            </q-item>
                          </q-list>
                        </q-menu>
                      </q-btn>
                    </div>
                  </div>
                </q-card-section>
                <h1 class="text-lg text-bold ml-2">
                  Illustration Design of Karok <br />
                  Homepage and about us
                </h1>

                <q-separator />
                <div>
                  <q-avatar size="26px" class="q-mb-sm q-mr-sm ml-4 mt-3">
                    <img src="https://cdn.quasar.dev/img/boy-avatar.png" />
                  </q-avatar>
                  <q-icon name="flag" color="grey" class="ml-28" size="20px" />

                  <p style="display: inline" class="text-grey">April 6</p>
                  <q-icon
                    name="comment"
                    color="grey"
                    class="ml-3"
                    size="20px"
                  />
                  <p style="display: inline" class="text-grey ml-1">5</p>
                </div>
              </q-card>
            </q-card-section>
          </div>
        </q-card>
      </div>

      <div class="q-pa-md mt-28 fixed ml-[550px]">
        <q-card
          flat
          outline
          bordered
          class="border-gray-500"
          style="border-radius: 28px; border-width: 2px"
        >
          <div class="bg-gradient-to-r from-green-50 to-pink-50">
            <q-card-section class="flex align-center justify-center">
              <q-icon
                name="fiber_manual_record"
                class="text-yellow-400 w-6 h-6 mr-2 mt-2 rounded-full"
              />
              <h1 class="text-lg text-bold">In Progress</h1>
            </q-card-section>
            <q-card-section>
              <q-btn
                color="grey"
                class="bg-white"
                outline
                rounded-lg
                style="border-radius: 16px"
              >
                <div class="text-black w-64 text-2xl">+</div>
              </q-btn>
            </q-card-section>
            <q-card-section>
              <q-card flat bordered>
                <q-card-section>
                  <div class="row items-center no-wrap">
                    <div class="col-auto">
                      <q-btn class="bg-blue" rounded unelevated
                        >Web Design</q-btn
                      >

                      <q-btn color="grey-7 ml-24" round flat icon="more_horiz">
                        <q-menu cover auto-close>
                          <q-list>
                            <q-item clickable>
                              <q-item-section>Remove Card</q-item-section>
                            </q-item>
                            <q-item clickable>
                              <q-item-section>Send Feedback</q-item-section>
                            </q-item>
                            <q-item clickable>
                              <q-item-section>Share</q-item-section>
                            </q-item>
                          </q-list>
                        </q-menu>
                      </q-btn>
                    </div>
                  </div>
                </q-card-section>
                <h1 class="text-lg text-bold ml-2">
                  Concept Landing page Redesign
                </h1>
                <div class="text-grey ml-2">
                  According to base camp officials,
                  <br />
                  South West England, also broke his

                  <br />summits of the world's highest peak.
                </div>
                <div class="ml-2">Project Progress</div>
                <div class="ml-2 mr-2">
                  <q-slider
                    v-model="standard"
                    :min="0"
                    :max="100"
                    track-size="5px"
                    color="green"
                    thumb-size="0"
                  />
                </div>
                <q-separator />
                <div>
                  <q-avatar size="26px" class="q-mb-sm q-mr-sm ml-4 mt-3">
                    <img src="https://cdn.quasar.dev/img/boy-avatar.png" />
                  </q-avatar>
                  <q-icon name="flag" color="grey" class="ml-28" size="20px" />

                  <p style="display: inline" class="text-grey">April 6</p>
                  <q-icon
                    name="comment"
                    color="grey"
                    class="ml-3"
                    size="20px"
                  />
                  <p style="display: inline" class="text-grey ml-1">2</p>
                </div>
              </q-card>
            </q-card-section>
            <q-card-section>
              <q-card flat bordered>
                <q-card-section>
                  <div class="row items-center no-wrap">
                    <div class="col-auto">
                      <q-btn class="bg-orange" rounded unelevated
                        >Illustration</q-btn
                      >

                      <q-btn color="grey-7 ml-20" round flat icon="more_horiz">
                        <q-menu cover auto-close>
                          <q-list>
                            <q-item clickable>
                              <q-item-section>Remove Card</q-item-section>
                            </q-item>
                            <q-item clickable>
                              <q-item-section>Send Feedback</q-item-section>
                            </q-item>
                            <q-item clickable>
                              <q-item-section>Share</q-item-section>
                            </q-item>
                          </q-list>
                        </q-menu>
                      </q-btn>
                    </div>
                  </div>
                </q-card-section>
                <h1 class="text-lg text-bold ml-2">
                  Illustration Design of Karok <br />
                  Homepage and about us
                </h1>

                <q-separator />
                <div>
                  <q-avatar size="26px" class="q-mb-sm q-mr-sm ml-4 mt-3">
                    <img src="https://cdn.quasar.dev/img/boy-avatar.png" />
                  </q-avatar>
                  <q-icon name="flag" color="grey" class="ml-28" size="20px" />

                  <p style="display: inline" class="text-grey">April 6</p>
                  <q-icon
                    name="comment"
                    color="grey"
                    class="ml-3"
                    size="20px"
                  />
                  <p style="display: inline" class="text-grey ml-1">5</p>
                </div>
              </q-card>
            </q-card-section>
          </div>
        </q-card>
      </div>

      <div class="q-pa-md mt-28 fixed ml-[890px]">
        <q-card
          flat
          outline
          bordered
          class="border-gray-500"
          style="border-radius: 28px; border-width: 2px"
        >
          <div class="bg-gradient-to-r from-green-50 to-pink-50">
            <q-card-section class="flex align-center justify-center">
              <q-icon
                name="fiber_manual_record"
                class="text-purple-400 w-6 h-6 mr-2 mt-2 rounded-full"
              />
              <h1 class="text-lg text-bold">In Review</h1>
            </q-card-section>
            <q-card-section>
              <q-btn
                color="grey"
                class="bg-white"
                outline
                rounded-lg
                style="border-radius: 16px"
              >
                <div class="text-black w-72 text-2xl">+</div>
              </q-btn>
            </q-card-section>

            <q-card-section>
              <q-card flat bordered>
                <q-card-section>
                  <div class="row items-center no-wrap">
                    <div class="col-auto">
                      <q-btn class="bg-blue" rounded unelevated>Data</q-btn>

                      <q-btn color="grey-7 ml-48" round flat icon="more_horiz">
                        <q-menu cover auto-close>
                          <q-list>
                            <q-item clickable>
                              <q-item-section>Remove Card</q-item-section>
                            </q-item>
                            <q-item clickable>
                              <q-item-section>Send Feedback</q-item-section>
                            </q-item>
                            <q-item clickable>
                              <q-item-section>Share</q-item-section>
                            </q-item>
                          </q-list>
                        </q-menu>
                      </q-btn>
                    </div>
                  </div>
                </q-card-section>
                <h1 class="text-lg text-bold ml-2">Data Presentation of IMW</h1>
                <div class="text-grey ml-2">
                  IMW* Official Site- Empower your teams.<br />Take your project
                  data management skills
                </div>
                <div>
                  <div class="inline ml-2">Excel</div>
                  <q-checkbox
                    left-label
                    v-model="green"
                    class="ml-60"
                    color="teal"
                    checked-icon="task_alt"
                    unchecked-icon="highlight_off"
                  />
                </div>

                <div>
                  <div class="inline ml-2">MS Word</div>
                  <q-checkbox
                    left-label
                    v-model="green"
                    class="ml-[220px]"
                    color="teal"
                    checked-icon="task_alt"
                    unchecked-icon="highlight_off"
                  />
                </div>
                <div>
                  <div class="inline ml-2">Spreadsheet</div>
                  <q-checkbox
                    left-label
                    v-model="green"
                    class="ml-[200px]"
                    color="teal"
                    checked-icon="task_alt"
                    unchecked-icon="highlight_off"
                  />
                </div>
                <div>
                  <div class="inline ml-2">LinkIT</div>
                  <q-checkbox
                    left-label
                    v-model="green"
                    class="ml-60"
                    color="teal"
                    checked-icon="task_alt"
                    unchecked-icon="highlight_off"
                  />
                </div>

                <q-separator />
                <div>
                  <q-avatar size="26px" class="q-mb-sm q-mr-sm ml-4 mt-3">
                    <img src="https://cdn.quasar.dev/img/boy-avatar.png" />
                  </q-avatar>
                  <q-icon name="flag" color="grey" class="ml-40" size="20px" />

                  <p style="display: inline" class="text-grey">April 6</p>
                  <q-icon
                    name="comment"
                    color="grey"
                    class="ml-3"
                    size="20px"
                  />
                  <p style="display: inline" class="text-grey ml-1">2</p>
                </div>
              </q-card>
            </q-card-section>
          </div>
        </q-card>
      </div>

      <div class="q-pa-md mt-28 fixed ml-[1270px]">
        <q-card
          flat
          outline
          bordered
          class="border-gray-500"
          style="border-radius: 28px; border-width: 2px"
        >
          <div class="bg-gradient-to-r from-green-50 to-pink-50">
            <q-card-section class="flex align-center justify-center">
              <q-icon
                name="fiber_manual_record"
                class="text-green-400 w-6 h-6 mr-2 mt-2 rounded-full"
              />
              <h1 class="text-lg text-bold">Done</h1>
            </q-card-section>
            <q-card-section>
              <q-btn
                color="grey"
                class="bg-white"
                outline
                rounded-lg
                style="border-radius: 16px"
              >
                <div class="text-black w-64 text-2xl">+</div>
              </q-btn>
            </q-card-section>
            <q-card-section>
              <q-card flat bordered>
                <q-card-section>
                  <div class="row items-center no-wrap">
                    <div class="col-auto">
                      <q-btn class="bg-orange" rounded unelevated
                        >Illustration</q-btn
                      >

                      <q-btn color="grey-7 ml-20" round flat icon="more_horiz">
                        <q-menu cover auto-close>
                          <q-list>
                            <q-item clickable>
                              <q-item-section>Remove Card</q-item-section>
                            </q-item>
                            <q-item clickable>
                              <q-item-section>Send Feedback</q-item-section>
                            </q-item>
                            <q-item clickable>
                              <q-item-section>Share</q-item-section>
                            </q-item>
                          </q-list>
                        </q-menu>
                      </q-btn>
                    </div>
                  </div>
                </q-card-section>
                <h1 class="text-lg text-bold ml-2">
                  Illustration Design of Karok <br />
                  Homepage and about us
                </h1>

                <q-separator />
                <div>
                  <q-avatar size="26px" class="q-mb-sm q-mr-sm ml-4 mt-3">
                    <img src="https://cdn.quasar.dev/img/boy-avatar.png" />
                  </q-avatar>
                  <q-icon name="flag" color="grey" class="ml-28" size="20px" />

                  <p style="display: inline" class="text-grey">April 6</p>
                  <q-icon
                    name="comment"
                    color="grey"
                    class="ml-3"
                    size="20px"
                  />
                  <p style="display: inline" class="text-grey ml-1">5</p>
                </div>
              </q-card>
            </q-card-section>
            <q-card-section>
              <q-card flat bordered>
                <q-card-section>
                  <div class="row items-center no-wrap">
                    <div class="col-auto">
                      <q-btn class="bg-blue" rounded unelevated>Data</q-btn>
                      <q-btn class="bg-pink ml-2" rounded unelevated
                        >Analysis</q-btn
                      >

                      <q-btn color="grey-7 ml-10" round flat icon="more_horiz">
                        <q-menu cover auto-close>
                          <q-list>
                            <q-item clickable>
                              <q-item-section>Remove Card</q-item-section>
                            </q-item>
                            <q-item clickable>
                              <q-item-section>Send Feedback</q-item-section>
                            </q-item>
                            <q-item clickable>
                              <q-item-section>Share</q-item-section>
                            </q-item>
                          </q-list>
                        </q-menu>
                      </q-btn>
                    </div>
                  </div>
                </q-card-section>
                <h1 class="text-lg text-bold ml-2">Data Presentation of IMW</h1>
                <div class="text-grey ml-2">
                  IMW* Official Site- Empower your teams.<br />Take your project
                  data management skills
                </div>
                <q-separator />
                <div>
                  <q-avatar size="26px" class="q-mb-sm q-mr-sm ml-4 mt-3">
                    <img src="https://cdn.quasar.dev/img/boy-avatar.png" />
                  </q-avatar>
                  <q-icon name="flag" color="grey" class="ml-28" size="20px" />

                  <p style="display: inline" class="text-grey">April 6</p>
                  <q-icon
                    name="comment"
                    color="grey"
                    class="ml-3"
                    size="20px"
                  />
                  <p style="display: inline" class="text-grey ml-1">2</p>
                </div>
              </q-card>
            </q-card-section>
          </div>
        </q-card>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import filter from 'src/assets/filter.svg';
import pen from 'src/assets/pen.svg';
import help from 'src/assets/help.svg';
import bell from 'src/assets/bell.svg';
const inputText = ref('');
// console.log('IndexPage component loaded');
const currentDate = new Date();

const formattedDate = ref(currentDate.toISOString().split('T')[0]);

const monthName = new Intl.DateTimeFormat('en-US', { month: 'long' }).format(
  currentDate
);

const dayName = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(
  currentDate
);
const standard = ref();
const green = ref();

// Output the month name and day name
console.log('Month Name:', monthName);
console.log('Day Name:', dayName);
</script>
