---
layout: default
title: 연혁
permalink: /history/
---
<section class="bg-gradient-to-br from-bacchus-600 to-bacchus-800 py-16 md:py-24">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
        <h1 class="text-4xl md:text-5xl font-bold text-white mb-4">연혁</h1>
        <p class="text-bacchus-100 text-lg">학과 관리자에서 Access, Bacchus로</p>
    </div>
</section>

<section class="py-16 md:py-24">
    <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
        {% for era in site.data.history %}
        <div class="mb-12">
            <h2 class="text-2xl font-bold text-gray-900 mb-6 flex flex-wrap items-center gap-3">
                <span class="{% if forloop.last %}bg-bacchus-600{% else %}bg-gray-700{% endif %} text-white text-lg px-3 py-1 rounded-lg">{{ era.years }}</span>
                {{ era.era }}
            </h2>
            <div class="space-y-4">
                {% for entry in era.entries %}
                <div class="{% if entry.mark %}bg-bacchus-50 border-bacchus-200{% else %}bg-white border-gray-200{% endif %} border rounded-2xl p-6 md:flex md:gap-6">
                    <div class="md:w-28 flex-shrink-0 text-sm font-semibold text-bacchus-700 mb-1 md:mb-0 md:pt-0.5">{{ entry.date }}</div>
                    <p class="text-gray-700">{{ entry.text }}</p>
                </div>
                {% endfor %}
            </div>
        </div>
        {% endfor %}
    </div>
</section>
