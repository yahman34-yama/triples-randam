# triples-randam
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Random tripleS Pinterest</title>
</head>
<body>
  <script>
    // tripleS 全24人（S1〜S24）
    const members = [
      "tripleS Yoon Seoyeon",
      "tripleS Jeong Hyerin",
      "tripleS Lee Jiwoo",
      "tripleS Kim Chaeyeon",
      "tripleS Kim Yooyeon",
      "tripleS Kim Soomin",
      "tripleS Kim Nakyoung",
      "tripleS Gong Yubin",
      "tripleS Kaede",
      "tripleS Seo Dahyun",
      "tripleS Kotone",
      "tripleS Kwak Yeonji",
      "tripleS Nien",
      "tripleS Park Sohyun",
      "tripleS Xinyu",
      "tripleS Mayu",
      "tripleS Lynn",
      "tripleS Joobin",
      "tripleS Jeong Hayeon",
      "tripleS Park Shion",
      "tripleS Kim Chaewon",
      "tripleS Sullin",
      "tripleS Seoah",
      "tripleS Jiyeon"
    ];

    // ランダムで組み合わせる検索ワード（毎回違う雰囲気の画像が出るようにする）
    const themes = [
      "kpop",
      "aesthetic",
      "outfit",
      "stage outfit",
      "airport fashion",
      "icon",
      "photoshoot"
    ];

    const member = members[Math.floor(Math.random() * members.length)];
    const theme = themes[Math.floor(Math.random() * themes.length)];
    const query = `${member} ${theme}`;
    const url = "https://www.pinterest.com/search/pins/?q=" + encodeURIComponent(query);

    window.location.replace(url);
  </script>
</body>
</html>
