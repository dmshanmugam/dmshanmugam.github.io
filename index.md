---
layout: default
content_class: biography
--- 

Hi! My name is Divya. I am a National Library of Medicine Fellow in Columbia’s Department of Biomedical Informatics.

My research develops methods that help us build **reliable AI systems** and **accelerate research** on human health and healthcare. For example, my collaborators and I have developed methods to [evaluate models](/pdfs/Neurips_2025_SSME_final.pdf) when reliable labels are scarce and to [study how diseases progress](https://arxiv.org/abs/2412.16406) while accounting for differences in access to care. Much of my work is motivated by clinical questions in cardiology <span class="citations">[<a href="https://jamanetwork.com/journals/jama-health-forum/fullarticle/2847117" title="Sources of Variation in Cardiovascular Care Cascades" aria-label="1. Sources of Variation in Cardiovascular Care Cascades">1</a>, <a href="https://proceedings.mlr.press/v106/shanmugam19a.html" title="Multiple Instance Learning for ECG Risk Stratification" aria-label="2. Multiple Instance Learning for ECG Risk Stratification">2</a>, <a href="https://proceedings.mlr.press/v174/raghu22a.html" title="Data Augmentation for Electrocardiograms" aria-label="3. Data Augmentation for Electrocardiograms">3</a>, <a href="https://proceedings.mlr.press/v287/chiang25a.html" title="Learning Disease Progression Models That Capture Health Disparities" aria-label="4. Learning Disease Progression Models That Capture Health Disparities">4</a>]</span> and women’s health <span class="citations">[<a href="https://www.nature.com/articles/s41598-023-34940-z" title="A multi-site study of the relationship between photoperiod and ovulation rate using Natural Cycles data" aria-label="5. A multi-site study of the relationship between photoperiod and ovulation rate using Natural Cycles data">5</a>, <a href="https://www.nature.com/articles/s44294-024-00011-5" title="Quantifying disparities in intimate partner violence: a machine learning method to correct for underreporting" aria-label="6. Quantifying disparities in intimate partner violence: a machine learning method to correct for underreporting">6</a>, <a href="https://proceedings.mlr.press/v340/krishnamoorthy26a.html" title="Survival Analysis with Limited Overlap and Censoring Distribution Shift" aria-label="7. Survival Analysis with Limited Overlap and Censoring Distribution Shift">7</a>]</span>.

I am always excited to work with students and collaborators on problems where clinical settings raise new technical questions. Previously, I was a postdoc at Cornell Tech, advised by Emma Pierson and Jenna Wiens. Before that, I earned my Ph.D. at MIT, where I was lucky to work with John Guttag. You can reach me at [dms2351@cumc.columbia.edu](mailto:dms2351@cumc.columbia.edu).

<section class="updates" aria-labelledby="updates-title">
  <h2 id="updates-title">News</h2>
  <ul tabindex="0" aria-labelledby="updates-title">
    {% for update in site.data.updates limit: 7 %}
    <li>
      <time datetime="{{ update.month }}">{{ update.month | append: '-01' | date: '%b %Y' }}</time>
      <span class="news-icon" aria-hidden="true">{{ update.icon }}</span>
      <span>{{ update.text | markdownify | remove: '<p>' | remove: '</p>' }}</span>
    </li>
    {% endfor %}
  </ul>
</section>
