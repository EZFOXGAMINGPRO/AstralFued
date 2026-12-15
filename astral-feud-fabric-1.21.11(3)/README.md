# Astral Feud (Fabric 1.21.11)

Setup: stand where you want the audience/host, look at where the board should go, run  /feud board build
(the board appears ~7 blocks in front of you, facing you, snapped to north/south/east/west).

Commands:
- /feud board build | remove   physical in-world board (chat board is used until you build one)
- /feud host                   claim host so only you can run commands
- /feud question [n]           next / numbered question
- /feud reveal <n>             flip answer n
- /feud strike                 buzzer + big X over the board
- /feud multiplier <1-3>
- /feud award <nova|nebula>    bank round points to a team
- /feud teamname <nova|nebula> <display name>
- /feud score <team> <+/-n>
- /feud scores | reload | reset | unhost

Questions: config/familyfeud/questions.json (up to 8 answers per question).
Theme: block ids at the top of PhysicalBoard.java, colors at the top of Game.java.
For the classic gold look set BACK_BLOCK to minecraft:gold_block.
If board text looks mirrored, set TEXT_YAW_FLIP to 0f in PhysicalBoard.java.

Build: ./gradlew build -> build/libs/. Java 21.
