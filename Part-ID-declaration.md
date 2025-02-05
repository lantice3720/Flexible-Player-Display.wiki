Inside the `rendertype_entity_translucent.vsh` shader, we get part ID using translation value of display entity. But it's not so handy since it counts every bend amount as a part. So, here is the full list of part ID and its corresponding part.

| Part ID | Part                   |
|---------|------------------------|
| 0       | head                   |   
| 1       | right arm              |
| 2       | right shoulder         |
| 4       | right upper elbow      |
| 5~64    | bent right upper elbow |
| 65      | right lower elbow      |
| 66~125  | bent right lower elbow |
| 126     | right hand             |
| 127     | left arm               |
| 128     | left shoulder          |
| 129     | left upper elbow       |
| 5~64    | bent left upper elbow  |
| 65      | left lower elbow       |
| 66~125  | bent left lower elbow  |
| 126     | left hand              |