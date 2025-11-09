<template>
  <v-container max-width="924">
    <v-row style="margin-top: 43px">
      <v-col cols="6" offset="6" style="height: 30px;">
        <v-row>
          <v-col class="w-100">
            <div style="width: 100%;">
              <div style="margin-left: 5px;margin-right: 5px;font-size: 18px;text-align: left">
                Life and career
              </div>
            </div>
          </v-col>
        </v-row>
      </v-col>
    </v-row>
    <v-row style="margin-top: -19px">
      <v-col cols="5" offset="0" style="height: 242px;">
        <v-row>
          <v-col class="w-100">
            <div style="
                height: 242px;
                width: 165px;
                border-radius: 10px;
                box-shadow: 0 2px 6px rgba(0,0,0,0.15);
                background-color: #fff;
                display: flex;
                flex-direction: column;
                align-items: center;
                overflow: hidden">
              <div style="width: 100%;height: 100%;flex: 1;display: flex;align-items: center;justifyContent: center" class="w-100">
                <div style="
          width: 100%;
          height: 100%;
          background-image: url('https://goota.id/linus.webp');
          background-position: center;
          background-size: cover;
        ">
                </div>

              </div>
              <div style="padding: 8px 12px;text-align: center;font-size: 16px;font-weight: 500;color: #333;width: 100%;box-sizing: border-box">Linus Torvalds</div>
            </div>
          </v-col>
        </v-row>
      </v-col>
    </v-row>
    <v-row style="margin-top: -212px">
      <v-col cols="6" offset="6" style="height: 347px;">
        <v-row>
          <v-col class="w-100">
            <div style="width: 100%;">
              <div style="margin-left: 5px;margin-right: 5px;font-size: 13px;text-align: left">
                His interest in computers began with a VIC-20[9] at the age of 11 in 1981. He started programming for it in BASIC, then later by directly accessing the 6502 CPU in machine code (he did not utilize assembly language).[10] He then purchased a Sinclair QL, which he modified extensively, especially its operating system. "Because it was so hard to get software for it in Finland", he wrote his own assembler and "(in addition to Pac-Man graphics libraries)"[11] for the QL, and a few games.[12][13] He wrote a Pac-Man clone, Cool Man.
              </div>
            </div>
          </v-col>
        </v-row>
      </v-col>
    </v-row>
  </v-container>
</template>
<script setup lang="ts">
import {onMounted, onBeforeUnmount, ref} from 'vue'


async function onClick (hash: string) {
  console.log(hash)
}
onMounted(() => {
})
onBeforeUnmount(() => {
})
</script>
