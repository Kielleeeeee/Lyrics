<!DOCTYPE html>
<!-- Kielle Andrie Santos -->
<!-- CYB-201 -->
<html>
<head>
    <style>
        body { font-family: sans-serif; padding: 20px; }
        h1, h2 { color: #444; }
        .section { margin-bottom: 20px; }
    </style>
</head>

<?php

$title = "Tourette's";
$artist = "Nirvana";
$mood = "chaotic";
$verbs = ["scream", "run", "fall"];
$adjectives = ["loud", "cold", "wild"];
$versecount = 2;
$repeatchorus = 2;

$verse = [
    "Verse",
    "Mayday, every day, my day",
    "Could've had a heart attack, my heart",
    "We don't know anything, my heart",
    "We all want something fair, my heart"
];

$chorus = [
    "Chorus",
    "Hey!",
    "Hey, hey!",
    "Hey, hey!",
    "Out of town, out of sight is my heart",
    "Queen of lies, today, my heart",
    "One more on the phone, my heart",
    "One more at the door of my heart",
    "Hey!",
    "Hey, hey!"
];

$bridge = [
    "Bridge",
    "Mean heart, cold heart",
    "Cold heart, cold heart",
    "Cold heart, cold heart",
    "Cold heart, cold heart",
    "Hey!"
];

echo "<h1>$title</h1>";
echo "<h2>by $artist</h2>";

echo "<div class='section'>";
foreach ($verse as $line) {
    echo "<p>$line</p>";
}

echo "</div>";  

echo "<div class='section'>";
for ($i = 0; $i < $repeatchorus; $i++) {
    foreach ($chorus as $line) {
        echo "<p>$line</p>";
    }
}

echo "</div>";

echo "<div class='section'>";
foreach ($bridge as $line) {
    echo "<p>$line</p>";
}

echo "</div>";

$totalLines = count($verse) + count($chorus) * $repeatchorus + count($bridge);
echo "<p><em>Total lines: $totalLines</em></p>";

?>

</body>
</html>
