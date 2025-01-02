# Dart CLI 앱을 쉽게 실행하는 방법: 플러터 프로젝트에서 `bin` 폴더 활용

플러터 앱 개발 중 CLI 앱을 만들 일이 생긴다면, `bin` 폴더를 활용하면 매우 간편하게 CLI 앱을 실행할 수 있습니다. 이번 포스팅에서는 플러터 프로젝트에 CLI 앱을 추가하고 실행하는 방법을 소개합니다.

---

## 1. `bin` 폴더 생성

플러터 프로젝트의 루트 디렉토리에 `bin` 폴더를 생성합니다. 이 폴더는 Dart CLI 스크립트를 저장하는 데 사용됩니다.

```bash
mkdir bin
```

---

## 2. Dart 파일 추가

`bin` 폴더 안에 원하는 이름의 Dart 파일을 생성합니다. 예를 들어, 간단한 계산기를 구현하기 위해 `interpreter.dart` 파일을 작성할 수 있습니다.

### `bin/interpreter.dart` 예시 코드

```dart
#!/usr/bin/env dart
// ignore_for_file: avoid_print

// 🎯 Dart imports:
import 'dart:io';

// 🌎 Project imports:
import 'package:calculator/features/calculator/data/datasources/calculator_local_datasource.dart';

void main() async {
  print('======================================');
  print('       CLI Calculator (v1.0)          ');
  print('======================================');
  print('Type "help" for usage instructions or "exit" to quit.');

  final history = <String>[]; // Save the calculation record

  void handleHistory() {
    if (history.isEmpty) {
      print('No history available.');
    } else {
      print('Calculation History:');
      for (final entry in history) {
        print('- $entry');
      }
    }
  }

  void clearConsole() {
    if (Platform.isWindows) {
      print(Process.runSync('cls', [], runInShell: true).stdout);
    } else {
      print(Process.runSync('clear', [], runInShell: true).stdout);
    }
  }

  void showHelp() {
    print('--------------------------------------');
    print('Instructions:');
    print('- Enter calculations (e.g., 2+3, 4*5/2).');
    print('- Supported operators: +, -, *, /.');
    print('- Commands:');
    print("  'help'     - Show usage instructions.");
    print("  'history'  - Show calculation history.");
    print("  'clear'    - Clear the console.");
    print("  'exit'     - Exit the application.");
    print('--------------------------------------');
  }

  void handleError(Object e) {
    if (e is FormatException) {
      print('ERROR: Invalid format. Please use a valid mathematical expression (e.g., 2+3).');
    } else if (e is UnsupportedError) {
      print('ERROR: Unsupported character or operator in the input.');
    } else {
      print('ERROR: An unexpected error occurred.');
    }
  }

  while (true) {
    stdout.write('> ');
    final input = stdin.readLineSync();
    if (input == null || input.toLowerCase() == 'exit') {
      print('Goodbye!');
      break;
    }
    if (input.toLowerCase() == 'help') {
      showHelp();
      continue;
    }
    if (input.toLowerCase() == 'history') {
      handleHistory();
      continue;
    }
    if (input.toLowerCase() == 'clear') {
      clearConsole();
      continue;
    }

    try {
      final result = CalculatorLocalDatasource().calculate(input);
      print('Result: $result');
      history.add('$input = $result');
    } catch (e) {
      handleError(e);
    }
  }
}
```

---

## 3. CLI 앱 실행하기

이제 생성한 CLI 앱을 실행할 차례입니다. `dart run` 명령어를 사용하여 CLI 앱을 실행합니다.

### 실행 명령어

```bash
dart run calculator:interpreter
```

- `<패키지 이름>`은 `pubspec.yaml` 파일에 정의된 프로젝트의 `name` 값을 사용합니다.
- `<파일 이름>`은 확장자 `.dart`를 제외한 `bin` 폴더 안의 파일 이름입니다.

### 실행 결과

```bash
Building package executable...
Built calculator:interpreter.
======================================
       CLI Calculator (v1.0)
======================================
Type "help" for usage instructions or "exit" to quit.
> 1/5
Result: 0.2
> 1/4
Result: 0.25
> 1/3
Result: 0.3333333333333333
> 1/2
Result: 0.5
> 1/1
Result: 1.0
> 1/0
Result: Infinity
> history
Calculation History:
- 1/5 = 0.2
- 1/4 = 0.25
- 1/3 = 0.3333333333333333
- 1/2 = 0.5
- 1/1 = 1.0
- 1/0 = Infinity
> help
--------------------------------------
Instructions:
- Enter calculations (e.g., 2+3, 4*5/2).
- Supported operators: +, -, *, /.
- Commands:
  'help'     - Show usage instructions.
  'history'  - Show calculation history.
  'clear'    - Clear the console.
  'exit'     - Exit the application.
--------------------------------------
>
```

---

## 4. CLI 앱 실행의 유용성

`dart run` 명령어와 `bin` 폴더를 활용하면, 다음과 같은 장점이 있습니다:

1. **간단한 실행**: 파일 이름과 인수만으로 CLI 앱을 바로 실행할 수 있습니다.
2. **프로젝트 내 통합**: 별도의 설정 없이 플러터 프로젝트 내에서 CLI 앱을 실행할 수 있습니다.
3. **테스트 및 디버깅 편의성**: CLI 환경에서 앱의 로직을 빠르게 테스트할 수 있습니다.

---

## 5. 마무리

이 방법을 활용하면 플러터 프로젝트에서 CLI 앱을 쉽고 빠르게 구현할 수 있습니다. 개발 중 반복적인 작업이나 간단한 스크립트를 실행해야 할 때 매우 유용하니, 꼭 활용해 보세요!

---

> **참고:** 더 복잡한 CLI 앱을 작성하려면 [Dart CLI 패키지](https://pub.dev/packages/args)를 사용해보세요. 다양한 옵션과 기능을 추가할 수 있습니다.
