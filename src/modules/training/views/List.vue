<template>
  <BasePage page-title="Übungen" navdrawer>
    <v-container fluid>
      <v-row class="mb-3">
        <v-col>
          <v-btn color="primary" @click="showCreateDialog">
            <v-icon start>mdi-plus</v-icon>
            Neue Übung
          </v-btn>
        </v-col>
        <v-col
          v-if="hasAnyRole(Acl.uebungGruppenBearbeiten)"
          class="d-flex justify-end align-center"
        >
          <v-btn prepend-icon="mdi-cog" @click="editGroupsDialog = true">
            Gruppen
          </v-btn>
        </v-col>
      </v-row>

      <v-data-table
        v-model="selected"
        :search="search"
        :headers="headers"
        :sort-by="sortBy"
        :items="items"
        item-value="id"
        :show-select="canDeleteMultipleTrainings"
      >
        <template #top>
          <v-row>
            <v-col md="6" lg="4" cols="12">
              <v-text-field
                v-model="search"
                prepend-inner-icon="mdi-magnify"
                clearable
                density="compact"
                placeholder="Suche"
              />
            </v-col>
            <v-col
              v-if="selected.length > 0"
              class="d-flex justify-end align-center"
            >
              <v-btn
                color="secondary"
                :loading="deleting"
                @click="confirmDeleteDialog = true"
              >
                Löschen
              </v-btn>
            </v-col>
          </v-row>
        </template>

        <template #[`item.startTime`]="{ item }">
          {{ formatDateTime(item.startTime) }}
        </template>

        <template #[`item.groups`]="{ item }">
          {{ item.groups?.join(", ") }}
        </template>

        <template #[`item.actions`]="{ item }">
          <v-btn variant="tonal" @click="showTraining(item.id)"> Öffnen </v-btn>
        </template>
      </v-data-table>
    </v-container>

    <BaseConfirmDialog
      v-model="confirmDeleteDialog"
      title="Löschen bestätigen"
      width="500"
      @confirm="deleteSelected"
    >
      Möchtest du die {{ selected.length }} ausgewählten Übungen wirklich
      löschen?
    </BaseConfirmDialog>

    <BaseCreateDialog
      v-model="createTrainingDialog"
      title="Übung erstellen"
      :loading="false"
      @create="createTraining"
    >
      <VForm ref="createTrainingForm">
        <v-text-field
          v-model="newTrainingTitle"
          label="Titel"
          :rules="[required]"
        />
        <v-select
          v-model="newTrainingGroups"
          :items="groups"
          multiple
          label="Gruppen"
          :rules="[required]"
        >
        </v-select>
      </VForm>
    </BaseCreateDialog>

    <EditGroupsDialog v-model="editGroupsDialog"></EditGroupsDialog>
  </BasePage>
</template>

<script setup lang="ts">
import EditGroupsDialog from "../components/EditGroupsDialog.vue";
import { formatDateTime, roundToNearestHalfHour } from "@/utils/dates";
import { useRouter } from "vue-router";
import { computed, ref } from "vue";
import { useAuthStore } from "@/stores/auth";
import { Acl } from "@/acl";
import { SortItem } from "@/models/SortItem";
import moment from "moment";
import { VForm } from "vuetify/components/VForm";
import { required } from "@/utils/rules";
import { useTrainingsStore } from "../stores/trainings";
import { useTrainingGroupsStore } from "../stores/trainingGroups";
import handleError from "@/utils/store/handleError";
import { showMessage } from "@/utils/notifications";

const router = useRouter();

const { hasAnyRole } = useAuthStore();

const headers = [
  { title: "Datum", key: "startTime", nowrap: true },
  { title: "Gruppen", key: "groups", nowrap: true },
  { title: "Titel", key: "title" },
  { title: "", key: "actions", sortable: false },
];

const sortBy: SortItem[] = [
  {
    key: "startTime",
    order: "desc",
  },
];

const trainingGroupsStore = useTrainingGroupsStore();
const trainingsStore = useTrainingsStore();
const items = computed(() =>
  hasAnyRole(Acl.alleUebungenAnzeigen)
    ? trainingsStore.trainingsReversed
    : trainingsStore.trainingsOfToday
);
const canDeleteMultipleTrainings = computed(() =>
  hasAnyRole(Acl.uebungImmerBearbeiten)
);

const groups = computed<string[]>(
  () => trainingGroupsStore.trainingGroups?.map((g) => g.name) ?? []
);

const search = ref("");
const createTrainingForm = ref<VForm>();
const createTrainingDialog = ref(false);
const newTrainingTitle = ref<string>();
const newTrainingGroups = ref<string[]>();
const editGroupsDialog = ref(false);
const selected = ref<string[]>([]);
const confirmDeleteDialog = ref(false);
const deleting = ref(false);

function showTraining(id: string) {
  router.push({ name: "TrainingShow", params: { id: id } });
}

function showCreateDialog() {
  newTrainingTitle.value = undefined;
  createTrainingDialog.value = true;
}

async function deleteSelected() {
  const selectedIds = [...selected.value].filter(
    (id) =>
      canDeleteMultipleTrainings.value &&
      items.value.some((training) => training.id === id)
  );
  try {
    deleting.value = true;
    for (const trainingId of selectedIds) {
      await trainingsStore.remove(trainingId);
    }
    showMessage(`${selectedIds.length} Übungen gelöscht`, "success");
    selected.value = [];
  } catch (error) {
    handleError(error);
  } finally {
    deleting.value = false;
  }
}

async function createTraining() {
  if (!createTrainingForm.value) {
    return;
  }

  if ((await createTrainingForm.value.validate()).valid) {
    const currentTime = moment();
    const startTime = roundToNearestHalfHour(currentTime.clone());
    const id = await trainingsStore.create({
      title: newTrainingTitle.value ?? "",
      groups: newTrainingGroups.value ?? undefined,
      creationTime: currentTime.unix(),
      startTime: startTime.unix(),
      endTime: startTime.add(2, "h").unix(),
    });

    if (id?.key) {
      createTrainingForm.value.reset();
      createTrainingDialog.value = false;

      showTraining(id.key);
    }
  }
}
</script>
