# Peralcatch
name: Build Pearl Catch
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v4
        with: {distribution: temurin, java-version: 25}
      - uses: gradle/actions/setup-gradle@v4
        with: {gradle-version: 9.6.0}
      - name: Write mod source
        run: |
          mkdir -p src/main/java/pearlcatch src/main/resources/assets/pearlcatch/lang
          cat > settings.gradle <<'X'
          pluginManagement {
            repositories {
              maven { url = 'https://maven.fabricmc.net/' }
              gradlePluginPortal()
            }
          }
          rootProject.name = 'pearlcatch'
          X
          cat > build.gradle <<'X'
          plugins { id 'net.fabricmc.fabric-loom' version '1.17-SNAPSHOT' }
          version = '1.0.0'
          dependencies {
            minecraft 'com.mojang:minecraft:26.3'
            implementation 'net.fabricmc:fabric-loader:0.19.5'
            implementation "net.fabricmc.fabric-api:fabric-api:${project.fapi}"
          }
          java { toolchain { languageVersion = JavaLanguageVersion.of(25) } }
          X
          cat > src/main/resources/fabric.mod.json <<'X'
          {
            "schemaVersion": 1,
            "id": "pearlcatch",
            "version": "1.0.0",
            "name": "Pearl Catch",
            "environment": "client",
            "entrypoints": {"client": ["pearlcatch.PearlCatch"]},
            "depends": {"minecraft": "26.3", "fabricloader": ">=0.19.5", "fabric-api": "*"}
          }
          X
          cat > src/main/resources/assets/pearlcatch/lang/en_us.json <<'X'
          {
            "key.category.pearlcatch.main": "Pearl Catch",
            "key.pearlcatch.vertical": "Vertical pearl catch",
            "key.pearlcatch.horizontal": "Horizontal pearl catch",
            "key.pearlcatch.up": "Horizontal: aim wind charge lower",
            "key.pearlcatch.down": "Horizontal: aim wind charge higher"
          }
          X
          cat > src/main/java/pearlcatch/PearlCatch.java <<'X'
          package pearlcatch;

          import com.mojang.blaze3d.platform.InputConstants;
          import net.fabricmc.api.ClientModInitializer;
          import net.fabricmc.fabric.api.client.event.lifecycle.v1.ClientTickEvents;
          import net.fabricmc.fabric.api.client.keymapping.v1.KeyMappingHelper;
          import net.minecraft.client.KeyMapping;
          import net.minecraft.client.Minecraft;
          import net.minecraft.client.player.LocalPlayer;
          import net.minecraft.network.chat.Component;
          import net.minecraft.resources.Identifier;
          import net.minecraft.world.InteractionHand;
          import net.minecraft.world.item.Item;
          import net.minecraft.world.item.ItemStack;
          import net.minecraft.world.item.Items;

          public class PearlCatch implements ClientModInitializer {
            private KeyMapping vertical, horizontal, lower, higher;
            private float offset = 4f;   // degrees below the pearl (horizontal)
            private int wait = -1;       // ticks until the wind charge
            private float yaw, pitch;

            @Override
            public void onInitializeClient() {
              KeyMapping.Category cat = KeyMapping.Category.register(
                  Identifier.fromNamespaceAndPath("pearlcatch", "main"));
              vertical = key("vertical", InputConstants.KEY_V, cat);
              horizontal = key("horizontal", InputConstants.KEY_B, cat);
              lower = key("up", InputConstants.KEY_RBRACKET, cat);
              higher = key("down", InputConstants.KEY_LBRACKET, cat);
              ClientTickEvents.END_CLIENT_TICK.register(this::tick);
            }

            private KeyMapping key(String name, int code, KeyMapping.Category cat) {
              return KeyMappingHelper.registerKeyMapping(new KeyMapping(
                  "key.pearlcatch." + name, InputConstants.Type.KEYSYM, code, cat));
            }

            private void tick(Minecraft mc) {
              LocalPlayer p = mc.player;
              if (p == null || mc.gameMode == null) { wait = -1; return; }
              while (lower.consumeClick()) adjust(p, 1f);
              while (higher.consumeClick()) adjust(p, -1f);
              if (wait > 0) { wait--; return; }
              if (wait == 0) {
                wait = -1;
                use(mc, p, Items.WIND_CHARGE, yaw, pitch);
                return;
              }
              if (vertical.consumeClick()) start(mc, p, true);
              else if (horizontal.consumeClick()) start(mc, p, false);
            }

            private void adjust(LocalPlayer p, float d) {
              offset += d;
              p.sendOverlayMessage(Component.literal("Horizontal offset: " + offset));
            }

            private void start(Minecraft mc, LocalPlayer p, boolean up) {
              int pearl = find(p, Items.ENDER_PEARL), wind = find(p, Items.WIND_CHARGE);
              if (pearl < 0 || wind < 0) {
                p.sendOverlayMessage(Component.literal("Put pearls and wind charges in your hotbar"));
                return;
              }
              if (p.getCooldowns().isOnCooldown(p.getInventory().getItem(pearl))
                  || p.getCooldowns().isOnCooldown(p.getInventory().getItem(wind))) return;
              yaw = p.getYRot();
              float look = p.getXRot();
              float pearlPitch = up ? -90f : look;
              pitch = up ? -90f : Math.min(90f, look + offset);
              use(mc, p, Items.ENDER_PEARL, yaw, pearlPitch);
              wait = 0; // wind charge on the next tick
            }

            private int find(LocalPlayer p, Item item) {
              for (int i = 0; i < 9; i++) {
                ItemStack s = p.getInventory().getItem(i);
                if (s.is(item)) return i;
              }
              return -1;
            }

            private void use(Minecraft mc, LocalPlayer p, Item item, float y, float x) {
              int slot = find(p, item);
              if (slot < 0) return;
              int oldSlot = p.getInventory().getSelectedSlot();
              float oy = p.getYRot(), ox = p.getXRot();
              p.getInventory().setSelectedSlot(slot);
              p.setYRot(y);
              p.setXRot(x);
              mc.gameMode.useItem(p, InteractionHand.MAIN_HAND);
              p.setYRot(oy);
              p.setXRot(ox);
              p.getInventory().setSelectedSlot(oldSlot);
            }
          }
          X
      - name: Build
        run: |
          FAPI=$(curl -fsS https://maven.fabricmc.net/net/fabricmc/fabric-api/fabric-api/maven-metadata.xml | grep -oP '(?<=<version>)[0-9.]+\+26\.3(?=</version>)' | sort -V | tail -1)
          echo "Fabric API $FAPI"
          gradle build -Pfapi="$FAPI"
      - uses: actions/upload-artifact@v4
        with:
          name: pearlcatch-jar
          path: build/libs/*.jar
