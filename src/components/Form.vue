<script setup lang="ts">
import ResumeData from '@/ts/resumeData'

const props = defineProps({
  resumeData: {
    type: ResumeData,
    required: true,
  },
})
</script>

<template>
  <div class="col-md-8">
    <h1 class="text-center mb-3">Конструктор резюме</h1>
    <!-- Форма ввода данных -->
    <div class="row">
      <div class="col">
        <div class="card">
          <div class="card-header bg-primary text-white">
            <h4 class="mb-0">Личная информация</h4>
          </div>
          <div class="card-body">
            <form @submit.prevent>
              <div class="mb-3">
                <label for="profession" class="form-label">Профессия *</label>
                <input
                  type="text"
                  class="form-control"
                  id="profession"
                  v-model="resumeData.profession"
                  required
                />
              </div>

              <div class="mb-3">
                <label for="city" class="form-label">Город *</label>
                <input
                  type="text"
                  class="form-control"
                  id="city"
                  v-model="resumeData.town"
                  required
                />
              </div>

              <div class="mb-3">
                <label for="photo" class="form-label">Ссылка на фото</label>
                <input
                  type="url"
                  class="form-control"
                  id="photo"
                  v-model="resumeData.photo_link"
                  placeholder="https://example.com/photo.jpg"
                />
              </div>

              <div class="mb-3">
                <label for="fullName" class="form-label">ФИО *</label>
                <input
                  type="text"
                  class="form-control"
                  id="fullName"
                  v-model="resumeData.fullName"
                  required
                />
              </div>

              <div class="mb-3">
                <label for="phone" class="form-label">Телефон *</label>
                <input
                  type="tel"
                  class="form-control"
                  id="phone"
                  v-model="resumeData.phone"
                  required
                />
              </div>

              <div class="mb-3">
                <label for="email" class="form-label">Email *</label>
                <input
                  type="email"
                  class="form-control"
                  id="email"
                  v-model="resumeData.email"
                  required
                />
              </div>

              <div class="mb-3">
                <label for="birthDate" class="form-label">Дата рождения</label>
                <input
                  type="date"
                  class="form-control"
                  id="birthDate"
                  v-model="resumeData.birthDate"
                />
              </div>

              <div class="mb-3">
                <label for="education" class="form-label">Образование</label>
                <textarea
                  class="form-control"
                  id="education"
                  rows="3"
                  v-model="resumeData.education"
                ></textarea>
              </div>

              <div class="mb-3">
                <label for="salary" class="form-label">Желаемая зарплата</label>
                <input
                  type="text"
                  class="form-control"
                  id="salary"
                  v-model="resumeData.salary"
                  placeholder="например, 100 000 руб."
                />
              </div>

              <div class="mb-3">
                <label for="skills" class="form-label">Ключевые навыки (через запятую)</label>
                <textarea
                  class="form-control"
                  id="skills"
                  rows="3"
                  v-model="resumeData.skill"
                  placeholder="JavaScript, Vue.js, TypeScript..."
                ></textarea>
              </div>

              <div class="mb-3">
                <label for="about" class="form-label">О себе</label>
                <textarea
                  class="form-control"
                  id="about"
                  rows="4"
                  v-model="resumeData.about"
                ></textarea>
              </div>
            </form>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped></style>
