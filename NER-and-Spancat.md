https://tecoholic.github.io/ner-annotator/

https://www.youtube.com/watch?v=YLQvVpCXpbU&t=489s

https://www.youtube.com/watch?v=Zi9DR4hRQrE

list of dictionaries

```
[
text: 'some text for Alex'
entities: [
(14, 17, 'Name')
]
]
```

add training data to DocBin type to create a .spacy

need to create a config file
- English
- ner
- CPU or GPU (transformer)
- optimize for efficiency/accuracy

```
pythom -m spacy train config.cfg --output ./ --paths.train ./train.spacy --paths.dev ./train.spacy (since we have no validation yet)
```

spans
```
('text', [(1, 32, 'span1')]) => DocBin
```

# Spancat
https://explosion.ai/blog/spancat

https://medium.com/data-analytics-at-nesta/a-deep-dive-into-spacys-span-categorisation-model-992024d047c2

# Train
https://www.youtube.com/watch?v=TKoPva69_6E&t=1s

# Evaluation
https://support.prodi.gy/t/ner-trained-model-analysis/6598/3 (score per entity)

https://www.youtube.com/watch?v=4V0JDdohxAk&list=PLBmcuObd5An559HbDr_alBnwVsGq-7uTF&index=3

https://www.youtube.com/watch?v=4V0JDdohxAk&list=PLBmcuObd5An559HbDr_alBnwVsGq-7uTF&index=3

https://www.youtube.com/watch?v=k1FtpADlusE&t=1s