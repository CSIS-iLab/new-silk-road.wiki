## Article model

Fields
- title [text; title of article]
- slug [generated from title; used in URLs]
- body [MarkdownField; ]
- related_articles [Relationship]
- tags [List of tags]
- categories [categories from Category model]


## Category model

Fields
- name [text; name of category]
- slug [generated from name; used in URLs]