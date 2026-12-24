<script setup>
import { useRoute, useRouter } from "vue-router";
import { computed, watch, onBeforeUnmount } from "vue";
import { useStudentsStore } from "../stores/students";
import { PASS_GRADE } from "../constants";

const route = useRoute();
const router = useRouter();
const store = useStudentsStore();

const students = computed(() => store.students);

const studentId = computed(() => Number(route.params.id));

const student = computed(
	() => students.value.find((s) => s.id === studentId.value) || null,
);

const currentIndex = computed(() =>
	students.value.findIndex((s) => s.id === studentId.value),
);

let redirectTimer = null;

watch(
	studentId,
	() => {
		clearTimeout(redirectTimer);

		if (!student.value) {
			redirectTimer = setTimeout(() => {
				router.push("/students");
			}, 3000);
		}
	},
	{ immediate: true },
);

onBeforeUnmount(() => {
	clearTimeout(redirectTimer);
});

function goToPrevious() {
	router.push({
		name: "student",
		params: { id: students.value[currentIndex.value - 1].id },
	});
}

function goToNext() {
	router.push({
		name: "student",
		params: { id: students.value[currentIndex.value + 1].id },
	});
}

function increaseStudentGrade() {
	store.increaseGrade(studentId.value);
}
</script>

<template>
	<q-page class="q-pa-md">
		<q-btn
			flat
			icon="arrow_back"
			label="Назад к списку"
			class="q-mb-md"
			@click="router.push('/students')"
		/>

		<div v-if="student">
			<h4 class="q-mt-none">{{ student.name }}</h4>

			<q-chip color="primary" text-color="white">
				Оценка: {{ student.grade }}
			</q-chip>

			<q-chip
				:color="student.grade >= PASS_GRADE ? 'positive' : 'negative'"
				text-color="white"
			>
				{{ student.grade >= PASS_GRADE ? "Сдал" : "Не сдал" }}
			</q-chip>

			<div class="q-mt-md">
				<q-btn
					label="Повысить оценку на 5"
					color="primary"
					unelevated
					no-caps
					:disable="student.grade >= 100"
					@click="increaseStudentGrade"
				/>
			</div>

			<div class="q-mt-md">
				<q-btn
					label="Предыдущий"
					color="primary"
					:disable="currentIndex === 0"
					@click="goToPrevious"
				/>

				<q-btn
					label="Следующий"
					color="primary"
					class="q-ml-sm"
					:disable="currentIndex === students.length - 1"
					@click="goToNext"
				/>
			</div>
		</div>

		<div v-else>
			<q-banner class="bg-negative text-white">
				Студент с ID {{ studentId }} не найден. Через 3 секунды произойдёт
				переход к списку студентов.
			</q-banner>
		</div>
	</q-page>
</template>
