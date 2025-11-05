<script setup lang="ts">
import ResumeData from '@/ts/resumeData'
import { computed } from 'vue'

const props = defineProps({
  resumeData: {
    type: ResumeData,
    required: true,
  },
})

const skillsArray = computed((): string[] => {
  if (!props.resumeData.skill) return []
  return props.resumeData.skill.split(',').filter((skill) => skill.trim() !== '')
})

const hasSkills = computed((): boolean => skillsArray.value.length > 0)

const handleImageError = (event: Event): void => {
  const target = event.target as HTMLImageElement
  target.src = 'https://via.placeholder.com/150'
}

const formatDate = (dateString: string): string => {
  if (!dateString) return ''
  const date = new Date(dateString)
  return date.toLocaleDateString('ru-RU')
}
</script>

<template>
  <div class="col-md-4">
    <div class="resume-container">
      <div class="text-center mb-4">
        <!-- Раз сайт не работает, запеку заглушку прямо в ссылку -->
        <img
          :src="
            resumeData.photo_link ||
            'data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTUwIiBoZWlnaHQ9IjE1MCIgdmlld0JveD0iMCAwIDE1MCAxNTAiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxyZWN0IHdpZHRoPSIxNTAiIGhlaWdodD0iMTUwIiBmaWxsPSIjZGRkIi8+Cjx0ZXh0IHg9Ijc1IiB5PSI3NSIgZm9udC1mYW1pbHk9IkFyaWFsLCBzYW5zLXNlcmlmIiBmb250LXNpemU9IjE0IiBmaWxsPSIjOTk5IiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBkeT0iLjNlbSI+Tm8gSW1hZ2U8L3RleHQ+Cjwvc3ZnPg=='
          "
          :alt="resumeData.fullName"
          class="resume-photo mb-3"
          @error="handleImageError"
        />
        <h2>{{ resumeData.fullName || 'ФИО' }}</h2>
        <h4 class="text-muted">{{ resumeData.profession || 'Профессия' }}</h4>
        <p class="text-muted">{{ resumeData.town || 'Город' }}</p>
      </div>

      <div class="resume-section">
        <h5>Контактная информация</h5>
        <div class="row">
          <div class="col-6">
            <strong>Телефон:</strong><br />
            {{ resumeData.phone || 'Не указан' }}
          </div>
          <div class="col-6">
            <strong>Email:</strong><br />
            {{ resumeData.email || 'Не указан' }}
          </div>
        </div>
        <div v-if="resumeData.birthDate" class="mt-2">
          <strong>Дата рождения:</strong><br />
          {{ formatDate(resumeData.birthDate) }}
        </div>
      </div>

      <div v-if="resumeData.education" class="resume-section">
        <h5>Образование</h5>
        <p style="white-space: pre-line">{{ resumeData.education }}</p>
      </div>

      <div v-if="hasSkills" class="resume-section">
        <h5>Ключевые навыки</h5>
        <ul class="skills-list">
          <li v-for="(skill, index) in skillsArray" :key="index">
            {{ skill.trim() }}
          </li>
        </ul>
      </div>

      <div v-if="resumeData.salary" class="resume-section">
        <h5>Желаемая зарплата</h5>
        <p>{{ resumeData.salary }}</p>
      </div>

      <div v-if="resumeData.about" class="resume-section">
        <h5>О себе</h5>
        <p style="white-space: pre-line">{{ resumeData.about }}</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.resume-photo {
  width: 100%;
  object-fit: cover;
}
</style>
