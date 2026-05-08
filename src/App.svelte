<script>
  import { onMount } from 'svelte';
  import maplibregl from 'maplibre-gl';

  let map_container;
  let map_obj;

  // ⭐ embed GeoJSON directly
  const hotelsData = {
  "type": "FeatureCollection",
  "features": [
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6917, 35.6895]}, "properties": {"name": "Sakura Grand Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7671, 35.6812]}, "properties": {"name": "Tokyo Bay Resort", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7024, 35.6586]}, "properties": {"name": "Shibuya Crossing Inn", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7738, 35.7148]}, "properties": {"name": "Asakusa Temple Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7514, 35.6938]}, "properties": {"name": "Imperial Palace View", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7456, 35.6581]}, "properties": {"name": "Roppongi Heights Lodge", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7002, 35.6897]}, "properties": {"name": "Shinjuku Night Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7687, 35.6704]}, "properties": {"name": "Ginza Luxury Suites", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7195, 35.6973]}, "properties": {"name": "Harajuku Fashion Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7312, 35.6654]}, "properties": {"name": "Akasaka Business Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7964, 35.7089]}, "properties": {"name": "Ueno Park Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6503, 35.6735]}, "properties": {"name": "Nakano Budget Stay", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7158, 35.6287]}, "properties": {"name": "Meguro Riverside Inn", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7421, 35.7312]}, "properties": {"name": "Ikebukuro Plaza Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7798, 35.6981]}, "properties": {"name": "Akihabara Tech Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7089, 35.6443]}, "properties": {"name": "Ebisu Garden Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6287, 35.6592]}, "properties": {"name": "Setagaya Quiet Lodge", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7612, 35.6487]}, "properties": {"name": "Tsukiji Market Inn", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6834, 35.7124]}, "properties": {"name": "Takadanobaba Student Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7287, 35.6785]}, "properties": {"name": "Yoyogi Park View", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8124, 35.6897]}, "properties": {"name": "Kinshicho Station Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6712, 35.6621]}, "properties": {"name": "Sasazuka Economy Inn", "stars": 1, "marker-color":"red"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7543, 35.7214]}, "properties": {"name": "Komagome Garden Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7834, 35.6734]}, "properties": {"name": "Nihonbashi Heritage Inn", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6945, 35.6189]}, "properties": {"name": "Jiyugaoka Boutique Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7412, 35.6923]}, "properties": {"name": "Ichigaya Castle View", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7687, 35.7421]}, "properties": {"name": "Nippori Traditional Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6134, 35.6784]}, "properties": {"name": "Kichijoji Forest Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7234, 35.6512]}, "properties": {"name": "Daikanyama Design Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7921, 35.7187]}, "properties": {"name": "Nishi-Nippori Budget Stay", "stars": 1, "marker-color":"red"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7145, 35.7089]}, "properties": {"name": "Mejiro Residential Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7789, 35.6598]}, "properties": {"name": "Hatchobori Business Inn", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6587, 35.6912]}, "properties": {"name": "Ogikubo Station Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7367, 35.6234]}, "properties": {"name": "Gotanda Tech Hub Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7567, 35.7089]}, "properties": {"name": "Suidobashi Sports Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8234, 35.7124]}, "properties": {"name": "Kameari Family Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6912, 35.6356]}, "properties": {"name": "Naka-Meguro Riverside", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7698, 35.6845]}, "properties": {"name": "Tokyo Station Grand", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7023, 35.7234]}, "properties": {"name": "Shimo-Ochiai Quiet Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7456, 35.6712]}, "properties": {"name": "Akasaka-Mitsuke Plaza", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8156, 35.6734]}, "properties": {"name": "Kameido Canal View", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6734, 35.6498]}, "properties": {"name": "Sangenjaya Triangle Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7287, 35.7156]}, "properties": {"name": "Zoshigaya Cultural Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7934, 35.6921]}, "properties": {"name": "Ryogoku Sumo Inn", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6412, 35.6634]}, "properties": {"name": "Meidaimae Student Lodge", "stars": 1, "marker-color":"red"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7589, 35.6634]}, "properties": {"name": "Shimbashi Salaryman Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7123, 35.6734]}, "properties": {"name": "Sendagaya Sport Complex Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.5987, 35.6812]}, "properties": {"name": "Mitaka Ghibli Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7812, 35.7289]}, "properties": {"name": "Machiya Traditional Stay", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7234, 35.6398]}, "properties": {"name": "Osaki Station Tower Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7687, 35.7567]}, "properties": {"name": "Nishi-Arai Family Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6845, 35.6087]}, "properties": {"name": "Den-en-chofu Garden Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7445, 35.6423]}, "properties": {"name": "Hiroo Embassy District Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6621, 35.7012]}, "properties": {"name": "Asagaya Pearl Center Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7567, 35.6987]}, "properties": {"name": "Ochanomizu University Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7089, 35.6845]}, "properties": {"name": "Shinjuku Gyoen Park Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8287, 35.6845]}, "properties": {"name": "Koto Ward Business Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7367, 35.7034]}, "properties": {"name": "Gokokuji Temple Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7198, 35.6134]}, "properties": {"name": "Musashi-Koyama Sky Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7734, 35.6512]}, "properties": {"name": "Kabuki-cho Entertainment Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6298, 35.6456]}, "properties": {"name": "Shimokitazawa Hipster Inn", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7823, 35.7412]}, "properties": {"name": "Minami-Senju Canal Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6934, 35.6612]}, "properties": {"name": "Yoyogi-Uehara Residential", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7645, 35.7234]}, "properties": {"name": "Tabata Local Inn", "stars": 1, "marker-color":"red"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7123, 35.6234]}, "properties": {"name": "Meguro Station Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.5834, 35.6723]}, "properties": {"name": "Musashino Nature Lodge", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7912, 35.6634]}, "properties": {"name": "Morishita Sumo District Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7456, 35.6289]}, "properties": {"name": "Shirokane Premium Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6712, 35.6812]}, "properties": {"name": "Nakano Broadway Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7789, 35.7034]}, "properties": {"name": "Nezu Shrine Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7234, 35.6923]}, "properties": {"name": "Waseda University Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6523, 35.6234]}, "properties": {"name": "Soshigaya-Okura Quiet Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7567, 35.6734]}, "properties": {"name": "Yurakucho Theatre Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8412, 35.6987]}, "properties": {"name": "Kameari Station East Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6845, 35.6523]}, "properties": {"name": "Komaba Campus Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7398, 35.7189]}, "properties": {"name": "Ikebukuro Sunshine Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8145, 35.7234]}, "properties": {"name": "Ayase Station Budget Inn", "stars": 1, "marker-color":"red"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7045, 35.6123]}, "properties": {"name": "Toritsudaigaku Academic Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7623, 35.6398]}, "properties": {"name": "Tsukijishijo Market Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6734, 35.7187]}, "properties": {"name": "Nakai Quiet Residential Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7289, 35.6587]}, "properties": {"name": "Aoyama Fashion Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8034, 35.6812]}, "properties": {"name": "Kikukawa Canal View Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6423, 35.6734]}, "properties": {"name": "Eifukucho Station Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7512, 35.7123]}, "properties": {"name": "Kasuga Dome City Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7867, 35.7345]}, "properties": {"name": "Mikawashima Local Stay", "stars": 1, "marker-color":"red"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6198, 35.6567]}, "properties": {"name": "Chitose-Karasuyama Park Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7698, 35.6923]}, "properties": {"name": "Kanda Book Town Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7156, 35.7312]}, "properties": {"name": "Higashi-Nagasaki Residential", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7423, 35.6156]}, "properties": {"name": "Meguro Sky Garden Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8234, 35.7289]}, "properties": {"name": "Kita-Ayase Station Inn", "stars": 1, "marker-color":"red"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6867, 35.6287]}, "properties": {"name": "Gakugei-Daigaku Student Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7589, 35.6567]}, "properties": {"name": "Uchisaiwaicho Government Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6634, 35.6987]}, "properties": {"name": "Koenji Vintage Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7734, 35.7189]}, "properties": {"name": "Sendagi Traditional Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7312, 35.6089]}, "properties": {"name": "Oimachi Waterfront Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.5912, 35.6634]}, "properties": {"name": "Inokashira Park Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7923, 35.6734]}, "properties": {"name": "Monzen-Nakacho Temple Inn", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7198, 35.6734]}, "properties": {"name": "Shinjuku-Sanchome Shopping Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6523, 35.6398]}, "properties": {"name": "Kyodo Residential Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7789, 35.6423]}, "properties": {"name": "Harumi Waterfront Resort", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7456, 35.7267]}, "properties": {"name": "Ikebukuro West Gate Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6745, 35.6156]}, "properties": {"name": "Yutenji Temple District Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7867, 35.7123]}, "properties": {"name": "Iriya Morning Market Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7089, 35.6512]}, "properties": {"name": "Shibuya Sakuragaoka Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8367, 35.6812]}, "properties": {"name": "Toyosu Market View Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6298, 35.6845]}, "properties": {"name": "Nishi-Ogikubo Jazz Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7623, 35.7056]}, "properties": {"name": "Hongo University District Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7267, 35.6456]}, "properties": {"name": "Omotesando Luxury Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6912, 35.7089]}, "properties": {"name": "Nakai Araiyakushi Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8123, 35.6587]}, "properties": {"name": "Sumiyoshi Canal District Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7534, 35.6845]}, "properties": {"name": "Marunouchi Business Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6634, 35.6534]}, "properties": {"name": "Shimo-Takaido Station Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7734, 35.7312]}, "properties": {"name": "Nishinippori Textile District Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7123, 35.6387]}, "properties": {"name": "Nakameguro Daikanyama Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8456, 35.7034]}, "properties": {"name": "Kita-Katsushika Family Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7398, 35.6734]}, "properties": {"name": "Kojimachi Embassy Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6123, 35.6923]}, "properties": {"name": "Kichijoji Inokashira Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7867, 35.6923]}, "properties": {"name": "Kuramae Craft District Inn", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7289, 35.6198]}, "properties": {"name": "Fudosan-Mae Business Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6745, 35.6734]}, "properties": {"name": "Higashi-Nakano Station Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7645, 35.6234]}, "properties": {"name": "Shiodome Tower Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7512, 35.7234]}, "properties": {"name": "Sugamo Jizo-dori Shopping Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6456, 35.6612]}, "properties": {"name": "Shibuya-Honmachi Residential", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7989, 35.7187]}, "properties": {"name": "Minowa Station Budget Hotel", "stars": 1, "marker-color":"red"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7178, 35.6612]}, "properties": {"name": "Meiji Jingu Forest Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8289, 35.6923]}, "properties": {"name": "Kinshicho Olinas Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6567, 35.6287]}, "properties": {"name": "Sakurashinmachi Family Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7756, 35.6587]}, "properties": {"name": "Kyobashi Art District Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7034, 35.7189]}, "properties": {"name": "Shin-Okubo Koreatown Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8134, 35.7389]}, "properties": {"name": "Kitasenju Shopping Street Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7423, 35.6512]}, "properties": {"name": "Roppongi Midtown Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6834, 35.6423]}, "properties": {"name": "Ikejiri-Ohashi Quiet Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7689, 35.7289]}, "properties": {"name": "Nippori Fabric Town Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7367, 35.6367]}, "properties": {"name": "Azabu-Juban International Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.5823, 35.6812]}, "properties": {"name": "Mitaka Station North Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7923, 35.6512]}, "properties": {"name": "Toyocho Metro Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7234, 35.6845]}, "properties": {"name": "Shinjuku Gyoemmae Park Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6412, 35.6812]}, "properties": {"name": "Hamadayama Green Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7812, 35.6812]}, "properties": {"name": "Bakurocho Textile Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7089, 35.6289]}, "properties": {"name": "Naka-Meguro Hillside Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8512, 35.6734]}, "properties": {"name": "Ariake Waterfront Resort", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7456, 35.7123]}, "properties": {"name": "Edogawabashi Canal Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6723, 35.6089]}, "properties": {"name": "Okusawa Residential Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7598, 35.7412]}, "properties": {"name": "Oji Paper Museum Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7189, 35.6523]}, "properties": {"name": "Sendagaya Station Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8367, 35.7189]}, "properties": {"name": "Ayase Budokan Sports Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6634, 35.6198]}, "properties": {"name": "Yoga Residential Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7734, 35.6387]}, "properties": {"name": "Tsukishima Monjya Street Inn", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7045, 35.7267]}, "properties": {"name": "Ochiai Station Budget Hotel", "stars": 1, "marker-color":"red"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7867, 35.7489]}, "properties": {"name": "Nishi-Arai Daishi Temple Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7356, 35.6678]}, "properties": {"name": "Akasaka TBS Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6089, 35.6589]}, "properties": {"name": "Sengawa Station Family Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8023, 35.6398]}, "properties": {"name": "Shinonome Bay View Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7289, 35.7089]}, "properties": {"name": "Gokokuji Five Story Pagoda Inn", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6523, 35.6923]}, "properties": {"name": "Minami-Asagaya Station Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7656, 35.6156]}, "properties": {"name": "Takeshiba Ferry Terminal Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6389, 35.6745]}, "properties": {"name": "Takaido Green Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7934, 35.6456]}, "properties": {"name": "Toyocho Station Inn", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6178, 35.6412]}, "properties": {"name": "Sakurajosui Local Stay", "stars": 1, "marker-color":"red"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7512, 35.6198]}, "properties": {"name": "Shinagawa Seaside Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6823, 35.7345]}, "properties": {"name": "Nerima Station Budget Inn", "stars": 1, "marker-color":"red"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8178, 35.6289]}, "properties": {"name": "Kiba Park View Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6456, 35.7089]}, "properties": {"name": "Saginomiya Residential Inn", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7823, 35.7567]}, "properties": {"name": "Toneri Park Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.5734, 35.6687]}, "properties": {"name": "Musashi-Sakai Station Lodge", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7145, 35.5987]}, "properties": {"name": "Futakotamagawa River Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8567, 35.6923]}, "properties": {"name": "Nishi-Kasai Metro Inn", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7423, 35.7456]}, "properties": {"name": "Komagome Heights Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6234, 35.6656]}, "properties": {"name": "Chitose-Funabashi Station Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7978, 35.7234]}, "properties": {"name": "Minamisenju Riverside Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6756, 35.6345]}, "properties": {"name": "Komazawa Park Lodge", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7867, 35.6234]}, "properties": {"name": "Toyosu LaLaport Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6645, 35.7056]}, "properties": {"name": "Numabukuro Station Hotel", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7334, 35.7389]}, "properties": {"name": "Otsuka Sun City Inn", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8234, 35.6456]}, "properties": {"name": "Kasai Rinkai Park Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6089, 35.6734]}, "properties": {"name": "Musashino Art University Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7512, 35.6734]}, "properties": {"name": "Hibiya Park View Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6912, 35.6734]}, "properties": {"name": "Nakano Sakaue Station Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7645, 35.7456]}, "properties": {"name": "Oku Residential Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8445, 35.7234]}, "properties": {"name": "Kameari Katsushika Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6567, 35.6456]}, "properties": {"name": "Gotokuji Temple Cat Inn", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7823, 35.6567]}, "properties": {"name": "Kayabacho Financial Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7056, 35.6456]}, "properties": {"name": "Daikanyama Hillside Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6234, 35.7123]}, "properties": {"name": "Shakujii-Koen Nature Lodge", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8123, 35.7456]}, "properties": {"name": "Ayase North Station Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7289, 35.6289]}, "properties": {"name": "Ebisu Station Plaza Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6678, 35.6089]}, "properties": {"name": "Toritsu-Daigaku Campus Inn", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7945, 35.6845]}, "properties": {"name": "Bakuro-Yokoyama Textile Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6345, 35.6567]}, "properties": {"name": "Shimo-Kitazawa Arts Inn", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7445, 35.6923]}, "properties": {"name": "Yotsuya Station Business Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8345, 35.6734]}, "properties": {"name": "Minami-Sunamachi Canal Inn", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6823, 35.6923]}, "properties": {"name": "Nakano-Sakaue Metro Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7156, 35.7456]}, "properties": {"name": "Narimasu Station Lodge", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7734, 35.6123]}, "properties": {"name": "Shinagawa Intercity Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6456, 35.6289]}, "properties": {"name": "Sakura-Shinmachi Residential", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8234, 35.7512]}, "properties": {"name": "Takenotsuka Station Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7367, 35.6089]}, "properties": {"name": "Takanawa Gateway Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6089, 35.6456]}, "properties": {"name": "Chitose-Karasuyama Quiet Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7923, 35.7089]}, "properties": {"name": "Nippori-Toneri Liner Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6567, 35.7234]}, "properties": {"name": "Hikarigaoka Park Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7678, 35.6456]}, "properties": {"name": "Shintomicho Waterfront Inn", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6912, 35.6089]}, "properties": {"name": "Jiyugaoka South Station Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8456, 35.6612]}, "properties": {"name": "Kasai Seaside Park Resort", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7234, 35.7567]}, "properties": {"name": "Akabane Station Business Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6234, 35.6389]}, "properties": {"name": "Kyodo Station Family Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8067, 35.7312]}, "properties": {"name": "Kita-Senju East Exit Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7456, 35.7567]}, "properties": {"name": "Jujo Shopping Street Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6734, 35.7389]}, "properties": {"name": "Nerima-Kasugacho Station Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7823, 35.6389]}, "properties": {"name": "Kachidoki Bridge View Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6445, 35.6823]}, "properties": {"name": "Araiyakushi Temple Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7589, 35.7289]}, "properties": {"name": "Komagome Station South Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8367, 35.6289]}, "properties": {"name": "Shin-Kiba Timber Town Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.5956, 35.6589]}, "properties": {"name": "Mitaka South Station Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7123, 35.7234]}, "properties": {"name": "Shimo-Ochiai Metro Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6823, 35.6234]}, "properties": {"name": "Gakugeidaigaku Campus Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8178, 35.6923]}, "properties": {"name": "Hirai Station Canal Inn", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7367, 35.7512]}, "properties": {"name": "Higashi-Jujo Shopping Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6678, 35.6612]}, "properties": {"name": "Yoyogi-Koen Forest Lodge", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7956, 35.6198]}, "properties": {"name": "Ariake Tennis Forest Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6123, 35.6812]}, "properties": {"name": "Kichijoji South Park Inn", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7645, 35.7089]}, "properties": {"name": "Hakusan Shrine District Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7889, 35.6678]}, "properties": {"name": "Hamacho Park Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6334, 35.6712]}, "properties": {"name": "Shimo-Takaido Budget Inn", "stars": 2, "marker-color":"orange"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7556, 35.6067]}, "properties": {"name": "Tennōzu Isle Waterfront Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6989, 35.7412]}, "properties": {"name": "Itabashi Station Central Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.8089, 35.6523]}, "properties": {"name": "Etchujima Maritime Hotel", "stars": 4, "marker-color":"green"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7267, 35.6089]}, "properties": {"name": "Shinagawa Prince Complex Hotel", "stars": 5, "marker-color":"blue"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6567, 35.6934]}, "properties": {"name": "Higashi-Koenji Vintage Inn", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.7912, 35.7389]}, "properties": {"name": "Nishiarai Daishi Gate Hotel", "stars": 3, "marker-color":"yellow"}},
    {"type": "Feature", "geometry": {"type": "Point", "coordinates": [139.6712, 35.6389]}, "properties": {"name": "Kamiuma Residential Hotel", "stars": 3, "marker-color":"yellow"}}
  ]
};

  // counters for dashboard - initialize from GeoJSON data
  let visible_cnt = $state(hotelsData.features.length);
  let five_star_cnt = $state(hotelsData.features.filter(f => f.properties.stars === 5).length);
  let four_star_cnt = $state(hotelsData.features.filter(f => f.properties.stars === 4).length);
  let three_star_cnt = $state(hotelsData.features.filter(f => f.properties.stars === 3).length);
  let two_star_cnt = $state(hotelsData.features.filter(f => f.properties.stars === 2).length);
  let one_star_cnt = $state(hotelsData.features.filter(f => f.properties.stars === 1).length);

  onMount(() => {
    // Initialize MapLibre map
    map_obj = new maplibregl.Map({
      container: map_container,
      center: [139.733, 35.677],
      zoom: 10,
      style: 'https://basemaps.cartocdn.com/gl/positron-gl-style/style.json'
    });

    //map_obj.addControl(new maplibregl.NavigationControl());

    map_obj.on('load', () => {
      // add GeoJSON as a single source
      map_obj.addSource('hotels', {
        type: 'geojson',
        data: hotelsData
      });

      // add points as circles
      map_obj.addLayer({
        id: 'hotels-layer',
        type: 'circle',
        source: 'hotels',
        paint: {
          'circle-radius': 5,
          'circle-color': ['get', 'marker-color'],
          'circle-stroke-width': 1,
          'circle-stroke-color': '#fff'
        }
      });

      // Update counts whenever user pans or zooms
      map_obj.on('moveend', updateCounts);
    });
  });

  // compute counts of visible hotels
  function updateCounts() {
    if (!map_obj) return;

    const visible = map_obj.queryRenderedFeatures({
      layers: ['hotels-layer']
    });

    visible_cnt = visible.length;
    five_star_cnt = visible.filter(f => f.properties.stars === 5).length;
    four_star_cnt = visible.filter(f => f.properties.stars === 4).length;
    three_star_cnt = visible.filter(f => f.properties.stars === 3).length;
    two_star_cnt = visible.filter(f => f.properties.stars === 2).length;
    one_star_cnt = visible.filter(f => f.properties.stars === 1).length;
  }
</script>

<svelte:head>
  <link rel='stylesheet' href='https://unpkg.com/maplibre-gl@5.3.0/dist/maplibre-gl.css' />
</svelte:head>
<section class='parent'>
  <h1 class='title'>
  Tokyo Hotels Map Dashboard
  <span class='hashtag'>#30daymapchallenge</span>
</h1>
  <section class='dashboard'>
    <div class='card'>
      <h3>All Hotels</h3>
      <p>{visible_cnt}</p>
    </div>
    <div class='card'>

      <h3>5⭐ Hotels</h3>
      <p>{five_star_cnt}</p>
    </div>
    <div class='card'>
      <h3>4⭐ Hotels</h3>
      <p>{four_star_cnt}</p>
    </div>
    <div class='card'>
      <h3>3⭐ Hotels</h3>
      <p>{three_star_cnt}</p>
    </div>
    <div class='card'>
      <h3>2⭐ Hotels</h3>
      <p>{two_star_cnt}</p>
    </div>
    <div class='card'>
      <h3>1⭐ Hotels</h3>
      <p>{one_star_cnt}</p>
    </div>
  </section>

  <div id='tokyo_map' bind:this={map_container}></div>
</section>

<style>
  :global(body) { 
    margin: 0; 
    padding: 0; 
    }

  .parent {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 2vh;
    margin: 0;
    padding: 0;
    height: 91vh;
  }

  .title {
    margin: 0;
    padding: 0;
  }

  .hashtag {
  font-size: 0.4em;
  font-weight: normal;
}

  .dashboard {
    display: flex;
    gap: 2vh;
    flex-wrap: wrap;
    justify-content: center;
    padding: 1em;
  }

  .card {
    background-color: #000;
    border-radius: 9em;
    padding: 1em 2em;
    text-align: center;
    transition: transform 0.2s;
  }

  .card:hover {
    transform: scale(1.05);
  }

  .card h3 {
    font-size: 1.3em;
    margin: 0 0 0 0;
    color: #fff;
  }

  .card p {
    font-size: 2em;
    font-weight: bold;
    color: #e63946;
    margin: 0;
  }

  #tokyo_map {
    height: 77vh;
    width: 77vw;
    border-radius: 4em;
  }
</style>
