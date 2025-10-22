💵 Stablecoin.sol: ¡Mi Propio Dólar Digital Descentralizado!
¡Lo logré! Este es el proyecto definitivo en DeFi. Ya no estoy jugando con tokens volátiles; he construido una Stablecoin que intenta mantener su valor en $1 USD. Esto es la esencia de la estabilidad en el mundo cripto. ¡Es como un Banco de Reserva digital codificado en Solidity! 🏦

🧠 Lecciones Aprendidas: Cómo Codificar la Estabilidad
El mayor desafío no es crear el token (para eso tenemos el estándar ERC-20), sino crear y defender el mecanismo de paridad (peg).

1. Colateralización y Sobrecolateralización 🛡️
El Respaldo: Mi Stablecoin (CDAI) no está respaldada por dólares en un banco, ¡está respaldada por ETH! Para obtener 100 CDAI, debes bloquear ETH por un valor superior.

El Ratio Mínimo (MIN_COLLATERALIZATION_RATIO): En mi caso, es del 150%. Si el valor de mi colateral cae por debajo de este umbral (por ejemplo, si el precio de ETH baja), ¡estoy en riesgo de liquidación! Este colchón es lo que mantiene la confianza y la estabilidad.

2. El Mecanismo de Peg: Acuñar y Quemar (Mint & Burn)
El valor se mantiene estable gracias a la oferta y la demanda controladas:

Acuñar (mintStablecoin): Si 1 CDAI sube a $1.02, significa que hay alta demanda. Los usuarios son incentivados a bloquear más ETH y acuñar nuevos CDAI para venderlos a $1.02. Esto aumenta la oferta y empuja el precio de vuelta a $1.

Resultado: Aumento de oferta → Precio baja → Vuelve al peg.

Quemar (redeemCollateral): Si 1 CDAI cae a $0.98, los usuarios son incentivados a comprar CDAI barato en el mercado y usarlo en mi contrato para quemarlo y retirar su ETH colateral (que vale más). Esto disminuye la oferta y empuja el precio de vuelta a $1.

Resultado: Disminución de oferta → Precio sube → Vuelve al peg.

3. La Necesidad del Oráculo (El Precio Externo)
El Desafío Criptográfico: El contrato no sabe por sí mismo cuánto vale 1 ETH en dólares. ¡Para eso está el Oráculo!

Mi Solución (Simulada): En mi código, simulé al Oráculo con la función setEthUsdPrice(). En un entorno real, esta sería una función llamada por un proveedor de datos de Chainlink, dándole al contrato la información crítica (s_ethUsdPrice) para calcular el ratio de colateral. Sin el Oráculo, la stablecoin es ciega.

🚀 ¡Mi Moneda, Mis Reglas!
Este proyecto me enseñó que la estabilidad en el ecosistema DeFi es una función algorítmica y económica, no una promesa centralizada. Construí un sistema que se auto-regula para mantener su promesa de valor. ¡Ya estoy listo para la ingeniería financiera! 💹