# Mini-Explorateurs : Le Monde des Couleurs

## Choix du moteur : Flutter + Flame/CustomPainter
- **Pourquoi Flutter** : moteur 2D performant, rendu vectoriel via Skia, pipeline stable sur Windows/macOS, export mobile iOS/Android natif. Hot-reload utile pour itérer sur l'UI enfant. 
- **Pourquoi pas MAUI** : meilleur tooling mobile mais rendu 2D moins mature pour jeux; Flutter/Flame offre animations, collisions, particules déjà optimisées. 
- **Libs clés** : [Flame](https://flame-engine.org/) pour la scène/physique légère, `CustomPainter`/`Canvas` pour outils de peinture, `rive` pour animations vectorielles facultatives. 
- **Contrôles** : abstractions pointer (tap/click), drag, multitouch (tablettes), support clavier limité (accessibilité PC). 

## Architecture logicielle
```
lib/
  main.dart                 # boot, routing, détection plateforme
  app_config.dart           # tailles, constantes couleurs/palettes
  services/
    save_service.dart       # stockage local (hydrated_bloc ou shared_preferences)
    audio_service.dart      # SFX/BGM + gestion volume enfant/parent
  core/
    events.dart             # bus d'événements (Streams) : progression, scoring
    game_state.dart         # modèle progression, profils enfants
    difficulty.dart         # règles d'ajustement dynamique
  ui/
    theme.dart              # typographie enfant, boutons larges
    screens/
      home_screen.dart      # carte du monde, badges
      settings_screen.dart  # contrôle parental, achats
      parental_gate.dart    # mini-test pour achat
    widgets/
      large_button.dart
      progress_badge.dart
  game/
    engine/
      world_scene.dart      # scène principale Flame
      scene_manager.dart    # transitions, overlays (menus)
      collision_layers.dart # couches pour hitboxes simples
    systems/
      color_fragment_system.dart # collecte/compte des fragments
      reward_system.dart         # badges, déblocages
    minigames/
      paint_splash/
        paint_game.dart
        brushes.dart
      memory_pairs/memory_game.dart
      shape_sort/shape_sort_game.dart
      rhythm/rhythm_game.dart
      logic_paths/logic_game.dart
    creative/
      creative_mode.dart    # éditeur léger (placement objets, peinture)
  assets/
    palettes.dart           # palettes pastel/vives
assets/
  sprites/                  # PNG/SVG simples
  audio/                    # musiques douces, SFX courts
  locale/                   # textes FR/EN…
```
- **Événements** : bus `StreamController` avec types (FragmentCollected, LevelCompleted, BadgeUnlocked). Les systèmes s’abonnent pour mettre à jour UI/progression.
- **Séparation** : `game/` contient logique Flame, `ui/` reste Flutter pur; communication via `ValueNotifier`/`Stream` pour découpler.

## Mini-jeux par tranche d’âge (2D)
### 4–6 ans
- **Peinture libre** : recolorer un décor à l’aide d’un gros pinceau (débloque fragments). 
- **Tri formes/couleurs** : glisser-déposer formes simples dans les paniers colorés. 
- **Pairs mémoire 2×3** : cartes illustrées, feedback sonore doux. 
### 7–9 ans
- **Puzzle tangram light** : assembler 5 pièces géométriques pour compléter une silhouette colorée. 
- **Chemins logiques** : relier un animal à sa maison en évitant obstacles (grille 6×6). 
- **Rythme couleurs** : répéter une séquence lumineuse (type Simon) avec 4 boutons.
### 10–12 ans
- **Tri avancé** : classer objets par attributs multiples (forme + motif) avec temps limité doux. 
- **Mélange de couleurs** : combiner primaires pour obtenir une cible (sliders ou palettes). 
- **Puzzle coulissant** : 3×3 ou 4×4 avec image du monde; temps adaptable.

## Progression évolutive
- **Carte du monde** : 5 biomes (Forêt Pastel, Plage Douce, Montagne Givrée, Désert Doré, Cité Arc-en-ciel). Chaque biome = hub + 3 mini-jeux. 
- **Fragments de Couleurs** : 10 fragments/restauration de biome. 
- **Badges** : Bronze/Argent/Or par mini-jeu (temps, précision). Affichés dans un album. 
- **Difficulté dynamique** : algorithme ajuste taille de grille, vitesse, nombre d’étapes selon taux de réussite/erreurs récents. 
- **Mode créatif** : débloqué après restauration d’un biome; peinture du décor, placement de stickers, changement d’ambiance (jour/nuit). 
- **Profils enfants** : sauvegarde locale multi-profils avec avatar animal. 

## UI/UX enfant
- Boutons larges (min 64px), coins arrondis, icônes explicites. 
- Typo lisible (Nunito, Fredoka). 
- Contraste élevé mais doux; confirmation visuelle + sonore à chaque action. 
- Navigation horizontale par cartes; pas de texte long, pictos + voix-off possible. 
- Indicateurs de progression colorés (barre de fragments). 
- Accessible souris/touch; drag assisté avec magnétisme.

## Direction artistique
- Cartoon doux, animaux magiques aux visages ronds. 
- Avant restauration : palette pastel désaturée, bruit léger. 
- Après : palette vive (arc-en-ciel), particules de confetti. 
- Sprites simples (SVG/PNG 256×256 max), ombres douces, animations 6–8 frames.

## Exemples de code (Flutter/Flame)
### Animation simple
```dart
class ColorFragment extends SpriteAnimationComponent {
  ColorFragment(Image spriteSheet)
      : super(animation: SpriteAnimation.fromFrameData(
          spriteSheet,
          SpriteAnimationData.sequenced(
            amount: 6,
            textureSize: Vector2(64, 64),
            stepTime: 0.08,
            loop: true,
          ),
        ));
}
```
### Collision 2D basique (rectangles)
```dart
class Player extends PositionComponent with CollisionCallbacks, HasGameRef<MyGame> {
  final double speed = 180;
  Player() {
    add(RectangleHitbox());
  }
  @override
  void update(double dt) {
    position += gameRef.joystick.delta * speed * dt;
  }
  @override
  void onCollision(Set<Vector2> points, PositionComponent other) {
    if (other is FragmentPickup) {
      gameRef.events.add(FragmentCollected(color: other.color));
      other.removeFromParent();
    }
  }
}
```
### Outil de peinture (CustomPainter)
```dart
class BrushStroke {
  final Offset pos;
  final double radius;
  final Color color;
  BrushStroke(this.pos, this.radius, this.color);
}

class PaintCanvas extends StatefulWidget {
  final Color initialColor;
  const PaintCanvas({super.key, required this.initialColor});
  @override
  State<PaintCanvas> createState() => _PaintCanvasState();
}

class _PaintCanvasState extends State<PaintCanvas> {
  final strokes = <BrushStroke>[];
  Color currentColor = Colors.red;
  double radius = 18;

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onPanUpdate: (d) => setState(() {
        strokes.add(BrushStroke(d.localPosition, radius, currentColor));
      }),
      child: CustomPaint(
        painter: _Painter(strokes),
        child: Container(color: Colors.white),
      ),
    );
  }
}

class _Painter extends CustomPainter {
  final List<BrushStroke> strokes;
  _Painter(this.strokes);
  @override
  void paint(Canvas canvas, Size size) {
    for (final s in strokes) {
      canvas.drawCircle(s.pos, s.radius, Paint()..color = s.color);
    }
  }
  @override
  bool shouldRepaint(_) => true;
}
```
### Transition de scène Flame
```dart
class SceneManager extends Component with HasGameRef<MyGame> {
  void switchTo(Component scene) {
    final overlay = FadeComponent(onComplete: () {
      gameRef.overlays.clear();
      gameRef.children.clear();
      gameRef.add(scene);
    });
    gameRef.add(overlay);
  }
}

class FadeComponent extends PositionComponent {
  double alpha = 0;
  final VoidCallback onComplete;
  FadeComponent({required this.onComplete});
  @override
  void update(double dt) {
    alpha += dt;
    if (alpha >= 1) {
      onComplete();
      removeFromParent();
    }
  }
  @override
  void render(Canvas canvas) {
    canvas.drawRect(size.toRect(), Paint()..color = Colors.black.withOpacity(alpha.clamp(0,1)));
  }
}
```
### Sauvegarde locale (shared_preferences)
```dart
class SaveService {
  static const _key = 'progress_v1';
  Future<void> save(GameState state) async {
    final prefs = await SharedPreferences.getInstance();
    prefs.setString(_key, jsonEncode(state.toJson()));
  }
  Future<GameState> load() async {
    final prefs = await SharedPreferences.getInstance();
    final raw = prefs.getString(_key);
    return raw == null ? GameState.empty() : GameState.fromJson(jsonDecode(raw));
  }
}
```

## Optimisation multiplateforme
- Ciblage 60 FPS : utiliser `SpriteBatch`, atlas sprites, tailles <512px. 
- Éviter overdraw : calques séparés, particules légères (max 50). 
- Inputs : abstraire `PointerDownEvent`/`MouseEvent` pour PC; zones tactiles larges. 
- Redimensionnement : `LayoutBuilder` + `camera.viewport` (Flame) pour ratios multiples, safe areas iOS. 
- Audio : fichiers courts OGG/MP3, lazy loading. 
- Bâtir assets vectoriels quand possible pour réduire tailles. 

## Monétisation éthique
- **Gratuit limité** : premiers biomes + 2 mini-jeux chacun. 
- **Achat unique** : débloque tout, sans pubs. 
- **Contrôle parental** : écran quiz simple + délai + confirmation système avant achat. 
- **Pas de collecte de données personnelle** hors sauvegarde locale. 

## Fiche Store
- **Catégorie** : Enfants / Éducatif / Jeux familiaux. 
- **PEGI** : 3 (contenu non violent). 
- **Description courte** : 
  - *"Explore, recolore et crée tes mondes magiques en résolvant de petits défis !"* 
- **Description longue** : 
  - Incarne un mini-explorateur et redonne vie à 5 mondes qui ont perdu leurs couleurs. 
  - Mini-jeux éducatifs de logique, mémoire, observation, peinture, puzzles. 
  - Difficulté qui s’ajuste à ton âge (4–12 ans) et badges à collectionner. 
  - Mode créatif pour peindre, placer des objets et choisir l’ambiance de chaque monde. 
  - Sans publicité intrusive, achat unique optionnel avec contrôle parental. 

## Plan de développement (Sprint unique sur 1 journée)
- **Heure 0–1** : installer l’environnement Flutter + Flame, créer le squelette du projet (routing, thème UI enfant, services audio/sauvegarde vides), intégrer un écran d’accueil minimal.
- **Heure 1–2** : mettre en place la carte du monde statique, les modèles de progression (fragments, badges), le bus d’événements et la sauvegarde locale fonctionnelle.
- **Heure 2–4** : développer les mini-jeux 4–6 ans (peinture libre, tri formes/couleurs, pairs mémoire 2×3) avec feedbacks visuels/sonores, connectés au système de fragments.
- **Heure 4–6** : développer les mini-jeux 7–9 ans (puzzle tangram light, chemins logiques 6×6, rythme couleurs type Simon), calibrer la difficulté dynamique v1 (tailles de grille, vitesse séquence).
- **Heure 6–8** : développer les mini-jeux 10–12 ans (tri avancé multi-attributs, mélange de couleurs, puzzle coulissant 3×3/4×4) et ajuster le système de badges (Bronze/Argent/Or) pour chaque.
- **Heure 8–9** : implémenter le mode créatif minimal (peinture décor, placement simple de stickers), activer les overlays de transitions et les paramètres de contrôle parental basiques pour l’achat unique.
- **Heure 9–10** : optimisation rapide (atlas sprites, limites particules, test redimensionnement PC/Mac + tablettes), passage sur typographies/icônes finales, vérification accessibilité (touch + souris).
- **Heure 10–12** : QA ciblée (run sur Windows/macOS dans l’émulateur/simulateur, build APK/IPA de test), correction des crashs, rédaction finale des fiches store et check PEGI 3.
