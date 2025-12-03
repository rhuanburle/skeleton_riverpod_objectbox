# Flutter Clean Architecture Template

Template de aplicativo Flutter seguindo **Clean Architecture** com **Riverpod**, **ObjectBox** e **Internacionalização (i18n)**.

## 🏗️ Arquitetura

Este projeto demonstra uma implementação completa de Clean Architecture com separação rigorosa entre camadas:

```
lib/
├── src/
│   ├── core/                    # Configurações centrais
│   │   ├── db/                  # Provider do ObjectBox
│   │   ├── di/                  # Dependency Injection (Riverpod Providers)
│   │   └── l10n/                # Internacionalização (i18n)
│   │       ├── app_localizations.dart
│   │       └── app_localizations.g.dart (gerado)
│   ├── data/                    # Camada de Dados
│   │   ├── datasources/         # Fontes de dados (ObjectBox)
│   │   ├── mappers/             # Conversão Model ↔ Entity
│   │   ├── models/              # Models do banco (ObjectBox @Entity)
│   │   └── repositories/        # Implementações de repositórios
│   ├── domain/                  # Camada de Domínio (Pura - sem dependências externas)
│   │   ├── entities/            # Entidades de negócio
│   │   ├── repositories/        # Interfaces de repositórios
│   │   └── usecases/            # Casos de uso
│   └── presentation/            # Camada de Apresentação
│       ├── app/                 # App Widget
│       ├── shared/              # Widgets Globais Reutilizáveis
│       │   └── widgets/         # AppTextField, AppButton, AppDialog, etc.
│       └── tasks/               # Feature: Tasks
│           ├── widgets/         # Widgets específicos da feature
│           ├── task_controller.dart      # Controller (Riverpod Generator)
│           └── task_list_page.dart       # UI
└── main.dart                    # Entry point

test/
├── unit/                        # Testes unitários
│   ├── data/
│   │   ├── mappers/
│   │   └── repositories/
│   └── domain/
│       └── usecases/
└── widget/                      # Testes de Widget
```

## 🎯 Princípios Aplicados

### 1. **Separação de Responsabilidades**
- **Domain**: Entidades puras, sem dependências de frameworks
- **Data**: Models com anotações do ObjectBox, Mappers para conversão
- **Presentation**: Controllers e UI nunca tocam Models do banco

### 2. **Dependency Injection**
- Riverpod Providers para toda a árvore de dependências
- Store do ObjectBox injetado via override no `main.dart`
- UseCases recebem repositórios via construtor

### 3. **DTOs (Data Transfer Objects)**
- `TaskModel`: Entidade do banco (ObjectBox)
- `Task`: Entidade de domínio (pura)
- `TaskMapper`: Conversão bidirecional

### 4. **Internacionalização (i18n)**
- Todos os textos da UI em arquivo separado (`app_localizations.dart`)
- Suporte a múltiplos idiomas (Inglês, Espanhol, Português)
- Fácil adicionar novos idiomas
- Provider Riverpod para gerenciar idioma atual

### 5. **Widgets Globais Reutilizáveis**
- Componentes de formulário configuráveis (AppTextField, AppDropdown, AppButton)
- Widgets de UI globais (AppDialog, AppEmptyState, AppErrorWidget)
- Todos os widgets seguem padrões do app e suportam i18n
- Facilita manutenção e consistência visual

### 6. **Testabilidade**
- Testes unitários com `mocktail`
- Testes de widget com `ProviderScope.overrides`
- Testes de traduções em múltiplos idiomas
- Cobertura de Mappers, Repositories e UseCases
- Testes para widgets globais

## 🚀 Como Usar

### Instalação

```bash
flutter pub get
dart run build_runner build --delete-conflicting-outputs
```

### Executar

```bash
flutter run
```

### Testes

```bash
# Todos os testes
flutter test

# Apenas unitários
flutter test test/unit

# Apenas widgets
flutter test test/widget
```

### Análise de Código

```bash
flutter analyze
```

## 📦 Dependências Principais

- **flutter_riverpod** ^3.0.3 - State Management
- **riverpod_annotation** ^3.0.3 - Code Generation
- **objectbox** ^5.0.3 - Banco de dados local
- **objectbox_flutter_libs** ^5.0.3 - Libs nativas
- **mocktail** ^1.0.0 - Mocking para testes

## 🔄 Fluxo de Dados

```
UI (Page)
  ↓
Controller (Riverpod Generator)
  ↓
UseCase
  ↓
Repository (Interface - Domain)
  ↓
RepositoryImpl (Data)
  ↓
Mapper (Model ↔ Entity)
  ↓
DataSource (ObjectBox)
  ↓
Database
```

## 🌍 Internacionalização (i18n)

### Usar Traduções na UI

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../../core/l10n/app_localizations.dart';

class MyPage extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final l10n = ref.watch(appLocalizationsProvider);
    
    return Scaffold(
      appBar: AppBar(title: Text(l10n.tasks)),
      body: Text(l10n.noTasksYet),
    );
  }
}
```

### Mudar Idioma do App

```dart
// Em qualquer lugar com acesso ao ref
ref.read(localeProvider.notifier).setLocale(AppLocale.pt);
```

### Adicionar Novo Idioma

1. **Adicionar ao enum `AppLocale`**:

```dart
enum AppLocale {
  en('en', 'English'),
  es('es', 'Español'),
  pt('pt', 'Português'),
  fr('fr', 'Français'), // Novo idioma
}
```

2. **Adicionar traduções no Map `_translations`**:

```dart
static const Map<String, Map<String, String>> _translations = {
  // ... idiomas existentes
  'fr': {
    'appTitle': 'Demo Riverpod + ObjectBox',
    'tasks': 'Tâches',
    'noTasksYet': 'Aucune tâche pour le moment.',
    'addOne': 'Ajoutez-en une!',
    'error': 'Erreur',
    'addTask': 'Ajouter une Tâche',
    'title': 'Titre',
    'description': 'Description',
    'descriptionOptional': 'Description (optionnelle)',
    'cancel': 'Annuler',
    'add': 'Ajouter',
  },
};
```

3. **Adicionar nova chave de tradução** (se necessário):

```dart
// 1. Adicionar getter na classe AppLocalizations
String get myNewKey => _translations[_currentLanguage]!['myNewKey']!;

// 2. Adicionar em todos os idiomas do Map _translations
'en': {
  // ... outras chaves
  'myNewKey': 'My New Text',
},
'es': {
  // ... outras chaves
  'myNewKey': 'Mi Nuevo Texto',
},
// ... etc
```

4. **Regenerar código**:

```bash
dart run build_runner build --delete-conflicting-outputs
```

## 📝 Criar Nova Feature

### 1. Domain Layer

```dart
// lib/src/domain/entities/my_entity.dart
class MyEntity {
  const MyEntity({required this.id, required this.name});
  final String id;
  final String name;
}

// lib/src/domain/repositories/my_repository.dart
abstract class MyRepository {
  Future<List<MyEntity>> getAll();
}

// lib/src/domain/usecases/my_feature/get_all.dart
class GetAll {
  const GetAll(this._repository);
  final MyRepository _repository;
  Future<List<MyEntity>> call() => _repository.getAll();
}
```

### 2. Data Layer

```dart
// lib/src/data/models/my_model.dart
@Entity()
class MyModel {
  @Id()
  int id;
  String name;
}

// lib/src/data/mappers/my_mapper.dart
class MyMapper {
  static MyEntity toDomain(MyModel model) => MyEntity(...);
  static MyModel toModel(MyEntity entity) => MyModel(...);
}

// lib/src/data/datasources/local_my_datasource.dart
class LocalMyDataSource {
  LocalMyDataSource({required Store store}) : _box = store.box<MyModel>();
  final Box<MyModel> _box;
  Future<List<MyModel>> getAll() async => _box.getAll();
}

// lib/src/data/repositories/my_repository_impl.dart
class MyRepositoryImpl implements MyRepository {
  @override
  Future<List<MyEntity>> getAll() async {
    final models = await _dataSource.getAll();
    return models.map(MyMapper.toDomain).toList();
  }
}
```

### 3. DI (Providers)

```dart
// lib/src/core/di/providers.dart
final myDataSourceProvider = Provider<LocalMyDataSource>((ref) {
  return LocalMyDataSource(store: ref.watch(storeProvider));
});

final myRepositoryProvider = Provider<MyRepository>((ref) {
  return MyRepositoryImpl(dataSource: ref.watch(myDataSourceProvider));
});

final getAllUseCaseProvider = Provider<GetAll>((ref) {
  return GetAll(ref.watch(myRepositoryProvider));
});
```

### 4. Presentation (com i18n)

```dart
// lib/src/presentation/my_feature/my_controller.dart
@riverpod
class MyController extends _$MyController {
  @override
  Future<List<MyEntity>> build() async {
    final getAll = ref.watch(getAllUseCaseProvider);
    return getAll();
  }
}

// lib/src/presentation/my_feature/my_page.dart
import '../../core/l10n/app_localizations.dart';

class MyPage extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final state = ref.watch(myControllerProvider);
    final l10n = ref.watch(appLocalizationsProvider);
    
    return Scaffold(
      appBar: AppBar(title: Text(l10n.tasks)),
      body: state.when(
        data: (items) => ListView(...),
        loading: () => CircularProgressIndicator(),
        error: (error, _) => Text('${l10n.error}: $error'),
      ),
    );
  }
}
```

### 5. Gerar Código

```bash
dart run build_runner build --delete-conflicting-outputs
```

## 🎨 Widgets Globais

O projeto inclui uma biblioteca de widgets globais reutilizáveis em `lib/src/presentation/shared/widgets/`:

### Widgets de Formulário

#### AppTextField
TextField configurável com validação, label, hint, etc.

```dart
AppTextField(
  controller: titleController,
  label: l10n.title,
  validator: (value) => value?.isEmpty ?? true ? l10n.required : null,
  autofocus: true,
)
```

#### AppDropdown
Dropdown genérico e tipado.

```dart
AppDropdown<String>(
  items: ['Option 1', 'Option 2'],
  value: selectedValue,
  onChanged: (value) => setState(() => selectedValue = value),
  label: 'Select',
  itemBuilder: (item) => 'Custom: $item', // Opcional
)
```

#### AppButton
Button configurável com múltiplos tipos e estados.

```dart
AppButton(
  label: l10n.add,
  onPressed: () => handleAdd(),
  type: AppButtonType.primary,
  size: AppButtonSize.medium,
  isLoading: isSubmitting,
  icon: Icons.add,
  fullWidth: true,
)

// Tipos disponíveis:
// - AppButtonType.primary
// - AppButtonType.secondary
// - AppButtonType.outlined
// - AppButtonType.text

// Tamanhos disponíveis:
// - AppButtonSize.small
// - AppButtonSize.medium
// - AppButtonSize.large
```

### Widgets de UI

#### AppDialog
Dialog wrapper com padrões do app.

```dart
AppDialog.show(
  context: context,
  title: l10n.addTask,
  content: Form(...),
  actions: [
    AppButton(label: l10n.cancel, onPressed: () => Navigator.pop(context)),
    AppButton(label: l10n.add, onPressed: handleAdd),
  ],
)
```

#### AppEmptyState
Widget para estados vazios.

```dart
AppEmptyState(
  title: l10n.noTasksYet,
  message: l10n.addOne,
  icon: Icons.task_alt,
  action: AppButton(
    label: l10n.addTask,
    onPressed: () => showAddDialog(),
  ),
)
```

#### AppErrorWidget
Widget para exibir erros de forma consistente.

```dart
AppErrorWidget(
  message: error.toString(),
  title: l10n.error,
  onRetry: () => ref.read(controllerProvider.notifier).build(),
)
```

## 🧪 Criar Testes

### Teste Unitário (Mapper)

```dart
test('toDomain converts Model to Entity', () {
  final model = MyModel(id: 1, name: 'Test');
  final entity = MyMapper.toDomain(model);
  expect(entity.name, 'Test');
});
```

### Teste Unitário (Repository com Mock)

```dart
class MockDataSource extends Mock implements LocalMyDataSource {}

test('getAll returns entities', () async {
  final mockDataSource = MockDataSource();
  final repository = MyRepositoryImpl(dataSource: mockDataSource);
  
  when(() => mockDataSource.getAll()).thenAnswer((_) async => [MyModel(...)]);
  
  final result = await repository.getAll();
  expect(result, isA<List<MyEntity>>());
});
```

### Teste de Widget (com i18n)

```dart
import 'package:flutter_clean_riverpod_objectbox_getit/src/core/l10n/app_localizations.dart';

testWidgets('displays list with translations', (tester) async {
  await tester.pumpWidget(
    ProviderScope(
      overrides: [
        localeProvider.overrideWithValue(AppLocale.en),
        myControllerProvider.overrideWith(() => MockController(...)),
      ],
      child: MaterialApp(home: MyPage()),
    ),
  );
  
  expect(find.text('Tasks'), findsOneWidget);
});

testWidgets('displays Spanish translations', (tester) async {
  await tester.pumpWidget(
    ProviderScope(
      overrides: [
        localeProvider.overrideWithValue(AppLocale.es),
        myControllerProvider.overrideWith(() => MockController(...)),
      ],
      child: MaterialApp(home: MyPage()),
    ),
  );
  
  expect(find.text('Tareas'), findsOneWidget);
});
```

## 🔒 Segurança

- Tipagem estrita (sem `dynamic`)
- Lints rigorosos (`flutter_lints`)
- Separação de camadas impede vazamento de lógica de banco
- Testes garantem comportamento esperado
- Textos sempre via traduções (nunca hardcoded)

## 📋 Checklist para Novo Projeto

Ao criar um novo projeto baseado neste template:

- [ ] Atualizar `pubspec.yaml` (nome do projeto, versão)
- [ ] Atualizar `main.dart` (nome do app)
- [ ] Limpar features de exemplo (Tasks)
- [ ] Configurar `AppLocalizations` com textos do novo projeto
- [ ] Adicionar idiomas necessários (en, es, pt ou outros)
- [ ] Atualizar `AppWidget` (título, tema)
- [ ] Criar primeira feature seguindo o padrão
- [ ] Configurar testes para nova feature
- [ ] Atualizar este README com informações específicas do projeto

## 📚 Referências

- [Clean Architecture (Uncle Bob)](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Riverpod Documentation](https://riverpod.dev)
- [ObjectBox Flutter](https://docs.objectbox.io/getting-started)

## 📄 Licença

Este é um template de código aberto para uso em projetos Flutter.
