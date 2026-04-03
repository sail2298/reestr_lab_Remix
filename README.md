# Remix / Hardhat rebuild

Собранный проект по PDF `Среда разработки Remix IDE.pdf`.

## Что включено
- `contracts/1_Storage.sol`
- `contracts/2_Owner.sol`
- `contracts/3_Ballot.sol`
- `contracts/4_VendingMachine.sol`
- `test/*.test.js` для Hardhat
- `remix-tests/*.sol` для Remix Solidity Unit Testing
- `hardhat.config.js`
- `package.json`

## Что удалось проверить здесь
- JavaScript-файлы и `hardhat.config.js` проходят синтаксическую проверку через `node --check`.

## Что не удалось запустить в контейнере
В контейнере отсутствует рабочий Solidity toolchain:
- `hardhat` не установлен
- `solc` не установлен
- установка зависимостей через `npm install` не отрабатывает из-за ограничений окружения

Поэтому полноценный `npx hardhat test` здесь не был выполнен.

## Как запустить у себя
```bash
npm install
npx hardhat test
```

Для Remix:
1. Загрузить `contracts/*.sol`
2. Загрузить `remix-tests/*.sol`
3. Запустить Solidity Unit Testing
