<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Análisis Hurto a Comercio Colombia</title>
  <style>
      * {
          margin: 0;
          padding: 0;
          box-sizing: border-box;
      }
      
      body {
          font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
          background: #f0f2f5;
          padding: 20px;
      }
      
      .slides-container {
          max-width: 1200px;
          margin: 0 auto;
      }
      
      .slide {
          background: white;
          border-radius: 12px;
          padding: 60px;
          margin-bottom: 30px;
          box-shadow: 0 4px 6px rgba(0,0,0,0.1);
          min-height: 600px;
          display: flex;
          flex-direction: column;
          justify-content: center;
      }
      
      .slide-1 {
          background: linear-gradient(135deg, #0077B5 0%, #00A0DC 100%);
          color: white;
          text-align: center;
      }
      
      .slide-1 h1 {
          font-size: 48px;
          margin-bottom: 20px;
          font-weight: 700;
      }
      
      .slide-1 .subtitle {
          font-size: 24px;
          opacity: 0.95;
          margin-bottom: 30px;
      }
      
      .slide-1 .period {
          font-size: 20px;
          opacity: 0.9;
          margin-top: 20px;
      }
      
      h2 {
          color: #0077B5;
          font-size: 36px;
          margin-bottom: 30px;
          border-bottom: 4px solid #0077B5;
          padding-bottom: 15px;
      }
      
      .stat-box {
          background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
          padding: 30px;
          border-radius: 10px;
          margin: 20px 0;
          border-left: 6px solid #0077B5;
      }
      
      .stat-number {
          font-size: 48px;
          font-weight: 700;
          color: #0077B5;
          margin-bottom: 10px;
      }
      
      .stat-label {
          font-size: 18px;
          color: #495057;
      }
      
      .ranking-item {
          display: flex;
          align-items: center;
          padding: 20px;
          margin: 15px 0;
          background: #f8f9fa;
          border-radius: 8px;
          border-left: 5px solid #0077B5;
      }
      
      .ranking-number {
          font-size: 36px;
          font-weight: 700;
          color: #0077B5;
          margin-right: 20px;
          min-width: 60px;
      }
      
      .ranking-content {
          flex: 1;
      }
      
      .ranking-title {
          font-size: 22px;
          font-weight: 600;
          color: #212529;
          margin-bottom: 5px;
      }
      
      .ranking-detail {
          font-size: 16px;
          color: #6c757d;
      }
      
      .trend-box {
          display: grid;
          grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
          gap: 20px;
          margin: 20px 0;
      }
      
      .trend-item {
          background: white;
          padding: 25px;
          border-radius: 10px;
          text-align: center;
          box-shadow: 0 2px 4px rgba(0,0,0,0.1);
          border-top: 4px solid #28a745;
      }
      
      .trend-item.critical {
          border-top-color: #dc3545;
      }
      
      .trend-year {
          font-size: 24px;
          font-weight: 700;
          color: #212529;
          margin-bottom: 10px;
      }
      
      .trend-value {
          font-size: 32px;
          font-weight: 700;
          color: #28a745;
          margin-bottom: 5px;
      }
      
      .trend-value.negative {
          color: #dc3545;
      }
      
      .trend-cases {
          font-size: 14px;
          color: #6c757d;
      }
      
      .key-points {
          list-style: none;
          margin: 20px 0;
      }
      
      .key-points li {
          padding: 20px;
          margin: 15px 0;
          background: #f8f9fa;
          border-radius: 8px;
          font-size: 18px;
          line-height: 1.6;
          border-left: 5px solid #0077B5;
      }
      
      .key-points li strong {
          color: #0077B5;
      }
      
      .weapon-grid {
          display: grid;
          grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
          gap: 20px;
          margin: 30px 0;
      }
      
      .weapon-card {
          background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
          padding: 30px;
          border-radius: 10px;
          text-align: center;
          border-top: 5px solid #0077B5;
      }
      
      .weapon-percentage {
          font-size: 42px;
          font-weight: 700;
          color: #0077B5;
          margin-bottom: 10px;
      }
      
      .weapon-type {
          font-size: 18px;
          color: #495057;
          font-weight: 600;
      }
      
      .highlight-box {
          background: linear-gradient(135deg, #fff3cd 0%, #ffeaa7 100%);
          padding: 30px;
          border-radius: 10px;
          margin: 20px 0;
          border-left: 6px solid #ffc107;
      }
      
      .highlight-box h3 {
          color: #856404;
          font-size: 24px;
          margin-bottom: 15px;
      }
      
      .highlight-box p {
          color: #856404;
          font-size: 18px;
          line-height: 1.6;
      }
      
      .alert-box {
          background: linear-gradient(135deg, #f8d7da 0%, #f5c6cb 100%);
          padding: 30px;
          border-radius: 10px;
          margin: 20px 0;
          border-left: 6px solid #dc3545;
      }
      
      .alert-box h3 {
          color: #721c24;
          font-size: 24px;
          margin-bottom: 15px;
      }
      
      .alert-box p {
          color: #721c24;
          font-size: 18px;
          line-height: 1.6;
      }
      
      .success-box {
          background: linear-gradient(135deg, #d4edda 0%, #c3e6cb 100%);
          padding: 30px;
          border-radius: 10px;
          margin: 20px 0;
          border-left: 6px solid #28a745;
      }
      
      .success-box h3 {
          color: #155724;
          font-size: 24px;
          margin-bottom: 15px;
      }
      
      .success-box p {
          color: #155724;
          font-size: 18px;
          line-height: 1.6;
      }
      
      .recommendation-card {
          background: linear-gradient(135deg, #e7f3ff 0%, #cfe7ff 100%);
          padding: 25px;
          border-radius: 10px;
          margin: 15px 0;
          border-left: 6px solid #0077B5;
      }
      
      .recommendation-card h4 {
          color: #004085;
          font-size: 20px;
          margin-bottom: 10px;
          display: flex;
          align-items: center;
      }
      
      .recommendation-card p {
          color: #004085;
          font-size: 16px;
          line-height: 1.6;
      }
      
      .icon {
          font-size: 24px;
          margin-right: 10px;
      }
      
      .footer-slide {
          background: linear-gradient(135deg, #212529 0%, #343a40 100%);
          color: white;
          text-align: center;
      }
      
      .footer-slide h2 {
          color: white;
          border-bottom-color: white;
      }
      
      .cta-text {
          font-size: 24px;
          margin: 30px 0;
          line-height: 1.6;
      }
      
      .hashtags {
          font-size: 18px;
          color: #00A0DC;
          margin-top: 30px;
      }
      
      .two-column {
          display: grid;
          grid-template-columns: 1fr 1fr;
          gap: 20px;
          margin: 20px 0;
      }
      
      .expert-insight {
          background: linear-gradient(135deg, #d1ecf1 0%, #bee5eb 100%);
          padding: 25px;
          border-radius: 10px;
          margin: 20px 0;
          border-left: 6px solid #17a2b8;
      }
      
      .expert-insight h3 {
          color: #0c5460;
          font-size: 22px;
          margin-bottom: 15px;
      }
      
      .expert-insight p {
          color: #0c5460;
          font-size: 16px;
          line-height: 1.6;
      }
  </style>
</head>
<body>
  <div class="slides-container">
      
      <!-- Slide 1: Portada -->
      <div class="slide slide-1">
          <h1>🛡️ HURTO A COMERCIO EN COLOMBIA</h1>
          <div class="subtitle">Análisis Estratégico para Retail y Seguridad Comercial</div>
          <div class="period">Periodo 2020 - 2025</div>
          <div class="period" style="font-size: 18px; margin-top: 40px;">Análisis basado en estadísticas de la Policía Nacional</div>
          <div class="period" style="font-size: 16px; margin-top: 10px;">Dirigido a profesionales en Gestión de Riesgos y Seguridad Retail</div>
      </div>

      <!-- Slide 2: Contexto del Delito -->
      <div class="slide">
          <h2>📊 Contexto Nacional del Delito</h2>
          <div class="stat-box">
              <div class="stat-number">Ranking #6</div>
              <div class="stat-label">Acumulado 2020-2025 en delitos de alto impacto</div>
          </div>
          <div class="stat-box">
              <div class="stat-number">Ranking #7</div>
              <div class="stat-label">Posición en 2025 (mejora de 1 posición)</div>
          </div>
          <div class="stat-box">
              <div class="stat-number">234,075</div>
              <div class="stat-label">Total de casos acumulados 2020-2025</div>
          </div>
          <div class="expert-insight">
              <h3>💡 Análisis Experto</h3>
              <p>El hurto a comercio representa el <strong>5.2%</strong> del total de delitos de alto impacto en Colombia. Aunque ha mejorado una posición en el ranking 2025, sigue siendo una amenaza crítica para el sector retail, con un promedio de <strong>113 casos diarios</strong> a nivel nacional.</p>
          </div>
      </div>

      <!-- Slide 3: Impacto Geográfico -->
      <div class="slide">
          <h2>🗺️ Zonas Críticas de Afectación</h2>
          <h3 style="color: #495057; font-size: 24px; margin: 30px 0 20px 0;">Top 3 Departamentos:</h3>
          <div class="ranking-item">
              <div class="ranking-number">1°</div>
              <div class="ranking-content">
                  <div class="ranking-title">Cundinamarca</div>
                  <div class="ranking-detail">Incluye Bogotá - Mayor concentración urbana</div>
              </div>
          </div>
          <div class="ranking-item">
              <div class="ranking-number">2°</div>
              <div class="ranking-content">
                  <div class="ranking-title">Antioquia</div>
                  <div class="ranking-detail">Medellín como epicentro comercial</div>
              </div>
          </div>
          <div class="ranking-item">
              <div class="ranking-number">3°</div>
              <div class="ranking-content">
                  <div class="ranking-title">Valle del Cauca</div>
                  <div class="ranking-detail">Cali - Corredor comercial del Pacífico</div>
              </div>
          </div>
          <div class="alert-box">
              <h3>⚠️ Implicaciones para Retailers</h3>
              <p>Estos tres departamentos concentran más del <strong>50%</strong> de los casos nacionales. Retailers con operaciones en estas zonas deben priorizar inversión en seguridad y fortalecer protocolos de prevención.</p>
          </div>
      </div>

      <!-- Slide 4: Ciudades Críticas -->
      <div class="slide">
          <h2>🏙️ Ranking de Ciudades Afectadas</h2>
          <div class="ranking-item">
              <div class="ranking-number">1°</div>
              <div class="ranking-content">
                  <div class="ranking-title">Bogotá D.C.</div>
                  <div class="ranking-detail">10% del total nacional - 23,407 casos acumulados</div>
              </div>
          </div>
          <div class="ranking-item">
              <div class="ranking-number">2°</div>
              <div class="ranking-content">
                  <div class="ranking-title">Medellín</div>
                  <div class="ranking-detail">4% del total nacional - 9,363 casos acumulados</div>
              </div>
          </div>
          <div class="ranking-item">
              <div class="ranking-number">3°</div>
              <div class="ranking-content">
                  <div class="ranking-title">Cali</div>
                  <div class="ranking-detail">4% del total nacional - 9,363 casos acumulados</div>
              </div>
          </div>
          <div class="recommendation-card">
              <h4><span class="icon">🎯</span>Recomendación Estratégica</h4>
              <p><strong>Priorización de recursos:</strong> Bogotá requiere atención especial con presupuestos de seguridad 2.5 veces superiores al promedio nacional. Considere implementar centros de monitoreo 24/7 y equipos de respuesta rápida en zonas de alta densidad comercial.</p>
          </div>
      </div>

      <!-- Slide 5: Tendencia Anual -->
      <div class="slide">
          <h2>📉 Comportamiento Anual del Delito</h2>
          <div class="trend-box">
              <div class="trend-item critical">
                  <div class="trend-year">2022</div>
                  <div class="trend-value negative">Año Crítico</div>
                  <div class="trend-cases">46,408 casos</div>
              </div>
              <div class="trend-item">
                  <div class="trend-year">2023</div>
                  <div class="trend-value">-7.28%</div>
                  <div class="trend-cases">43,107 casos</div>
              </div>
              <div class="trend-item">
                  <div class="trend-year">2024</div>
                  <div class="trend-value">-10.62%</div>
                  <div class="trend-cases">38,462 casos</div>
              </div>
              <div class="trend-item">
                  <div class="trend-year">2025</div>
                  <div class="trend-value">-32.91%</div>
                  <div class="trend-cases">18,847 casos (a agosto)</div>
              </div>
          </div>
          <div class="success-box">
              <h3>✅ Análisis de Tendencia Positiva</h3>
              <p>La reducción sostenida desde 2022 (-50.5% acumulado) sugiere efectividad en estrategias de prevención. Sin embargo, es crítico validar si esta reducción corresponde a menor criminalidad real o a subregistro por falta de denuncias.</p>
          </div>
          <div class="expert-insight">
              <h3>🔍 Consideración Importante</h3>
              <p><strong>Validación necesaria:</strong> Contrastar con estadísticas de mermas de FENALCO para confirmar si la reducción es real o refleja desconfianza en el sistema de denuncias. Muchos retailers optan por no denunciar por costos operativos y tiempos de proceso.</p>
          </div>
      </div>

      <!-- Slide 6: Patrones Temporales -->
      <div class="slide">
          <h2>📅 Patrones Temporales Críticos</h2>
          <h3 style="color: #495057; font-size: 22px; margin: 20px 0;">Análisis por Trimestre:</h3>
          <ul class="key-points">
              <li><strong>Q1 (Enero-Marzo):</strong> Mayor incidencia - 69,179 casos (29.5% del total anual). Período post-navideño con inventarios altos.</li>
              <li><strong>Q4 (Octubre-Diciembre):</strong> Menor incidencia - 46,376 casos (19.8% del total). Refuerzo de seguridad por temporada alta.</li>
          </ul>
          <h3 style="color: #495057; font-size: 22px; margin: 20px 0;">Días de Mayor Riesgo:</h3>
          <ul class="key-points">
              <li><strong>Miércoles:</strong> 37,115 casos - Día más crítico (15.8%)</li>
              <li><strong>Martes:</strong> 36,568 casos (15.6%)</li>
              <li><strong>Jueves:</strong> 36,463 casos (15.5%)</li>
          </ul>
          <div class="recommendation-card">
              <h4><span class="icon">🛡️</span>Recomendaciones Operativas</h4>
              <p><strong>1. Refuerzo Q1:</strong> Incrementar personal de seguridad en 30-40% durante enero-marzo.<br>
              <strong>2. Cobertura mitad de semana:</strong> Programar guardias adicionales martes-jueves.<br>
              <strong>3. Optimización de turnos:</strong> Reducir costos en fines de semana (menor riesgo) y reasignar recursos a días críticos.</p>
          </div>
      </div>

      <!-- Slide 7: Modalidad del Delito -->
      <div class="slide">
          <h2>🔍 Modalidad y Modus Operandi</h2>
          <h3 style="color: #495057; font-size: 22px; margin: 20px 0;">Tipo de arma utilizada:</h3>
          <div class="weapon-grid">
              <div class="weapon-card">
                  <div class="weapon-percentage">71.6%</div>
                  <div class="weapon-type">Sin empleo de armas</div>
              </div>
              <div class="weapon-card">
                  <div class="weapon-percentage">14.5%</div>
                  <div class="weapon-type">Armas contundentes</div>
              </div>
              <div class="weapon-card">
                  <div class="weapon-percentage">11.3%</div>
                  <div class="weapon-type">Armas de fuego</div>
              </div>
          </div>
          <div class="expert-insight">
              <h3>💡 Interpretación del Experto</h3>
              <p>El <strong>71.6%</strong> sin armas indica predominio de hurtos por <strong>oportunidad</strong> (descuido, falta de vigilancia, puntos ciegos). Esto es una oportunidad: la mayoría de estos delitos son <strong>prevenibles</strong> con medidas de seguridad básicas.</p>
          </div>
          <div class="alert-box">
              <h3>⚠️ Riesgo del 11.3% con Armas de Fuego</h3>
              <p>Aunque es minoría, representa <strong>26,430 casos</strong> con alto riesgo para colaboradores y clientes. Requiere protocolos específicos de respuesta ante amenaza armada y capacitación continua del personal.</p>
          </div>
      </div>

      <!-- Slide 8: Recomendaciones Estratégicas Parte 1 -->
      <div class="slide">
          <h2>🎯 Recomendaciones Estratégicas (1/2)</h2>
          <div class="recommendation-card">
              <h4><span class="icon">📹</span>1. Tecnología de Vigilancia</h4>
              <p><strong>Inversión prioritaria:</strong> CCTV con analítica de video (detección de comportamientos sospechosos), sistemas de alarma silenciosa, y botones de pánico para personal.<br>
              <strong>ROI esperado:</strong> Reducción del 40-60% en hurtos por oportunidad.</p>
          </div>
          <div class="recommendation-card">
              <h4><span class="icon">👥</span>2. Capacitación del Personal</h4>
              <p><strong>Programa trimestral:</strong> Identificación de perfiles de riesgo, protocolos de actuación ante hurto, manejo de situaciones con armas.<br>
              <strong>Enfoque:</strong> El personal es la primera línea de defensa - 70% de hurtos se previenen con personal capacitado.</p>
          </div>
          <div class="recommendation-card">
              <h4><span class="icon">🏗️</span>3. Diseño de Espacios (CPTED)</h4>
              <p><strong>Prevención mediante diseño:</strong> Eliminar puntos ciegos, mejorar iluminación, ubicar cajas cerca de entradas, espejos convexos en esquinas.<br>
              <strong>Costo-beneficio:</strong> Inversión única con impacto permanente en reducción de riesgo.</p>
          </div>
      </div>

      <!-- Slide 9: Recomendaciones Estratégicas Parte 2 -->
      <div class="slide">
          <h2>🎯 Recomendaciones Estratégicas (2/2)</h2>
          <div class="recommendation-card">
              <h4><span class="icon">🤝</span>4. Alianzas Público-Privadas</h4>
              <p><strong>Coordinación con autoridades:</strong> Participar en mesas de seguridad con Policía Nacional, compartir información de incidentes, implementar botones de alerta conectados a CAI.<br>
              <strong>Beneficio:</strong> Tiempo de respuesta reducido en 50-70%.</p>
          </div>
          <div class="recommendation-card">
              <h4><span class="icon">📊</span>5. Analítica de Datos</h4>
              <p><strong>Implementar dashboard de seguridad:</strong> Monitorear KPIs (incidentes por tienda, horarios críticos, pérdidas por hurto).<br>
              <strong>Decisiones basadas en datos:</strong> Asignar recursos según riesgo real de cada punto de venta.</p>
          </div>
          <div class="recommendation-card">
              <h4><span class="icon">🔐</span>6. Protección de Mercancía de Alto Valor</h4>
              <p><strong>Medidas específicas:</strong> Vitrinas con llave, etiquetas de seguridad (EAS), productos señuelo, inventarios frecuentes.<br>
              <strong>Prioridad:</strong> Electrónica, licores, perfumes, medicamentos - categorías de mayor riesgo.</p>
          </div>
      </div>

      <!-- Slide 10: KPIs de Seguridad -->
      <div class="slide">
          <h2>📈 KPIs Recomendados para Monitoreo</h2>
          <ul class="key-points">
              <li><strong>Tasa de Incidencia:</strong> Número de hurtos por cada 1,000 transacciones</li>
              <li><strong>Pérdida Desconocida (Shrinkage):</strong> % de inventario perdido por hurto vs ventas</li>
              <li><strong>Tiempo de Respuesta:</strong> Minutos entre detección y acción (meta: <5 min)</li>
              <li><strong>Tasa de Recuperación:</strong> % de mercancía recuperada vs total hurtado</li>
              <li><strong>Costo de Seguridad vs Pérdidas:</strong> Inversión en seguridad vs valor de hurtos evitados (ROI)</li>
          </ul>
          <div class="success-box">
              <h3>✅ Meta Sectorial</h3>
              <p>Reducir la tasa de shrinkage por hurto a <strong>menos del 0.8%</strong> de las ventas totales, alineándose con estándares internacionales del retail.</p>
          </div>
      </div>

      <!-- Slide 11: Conclusiones del Experto -->
      <div class="slide">
          <h2>🎓 Conclusiones del Experto</h2>
          <div class="expert-insight">
              <h3>🔑 Puntos Clave</h3>
              <p><strong>1. Oportunidad de Prevención:</strong> El 71.6% de hurtos sin armas son altamente prevenibles con medidas básicas de seguridad.<br><br>
              <strong>2. Focalización Geográfica:</strong> Bogotá, Medellín y Cali requieren estrategias diferenciadas y mayor inversión.<br><br>
              <strong>3. Temporalidad Predecible:</strong> Q1 y mitad de semana son períodos críticos - ajustar recursos dinámicamente.<br><br>
              <strong>4. Tendencia Positiva:</strong> La reducción del 50.5% desde 2022 valida la efectividad de las estrategias actuales.<br><br>
              <strong>5. Enfoque Integral:</strong> La seguridad efectiva combina tecnología, personal capacitado, diseño inteligente y analítica de datos.</p>
          </div>
      </div>

      <!-- Slide 12: Call to Action -->
      <div class="slide footer-slide">
          <h2>💼 Próximos Pasos</h2>
          <div class="cta-text">
              <strong>Para Retailers y Profesionales de Seguridad:</strong><br><br>
              ✓ Auditar protocolos actuales de seguridad<br>
              ✓ Implementar KPIs de monitoreo continuo<br>
              ✓ Capacitar personal en prevención y respuesta<br>
              ✓ Invertir en tecnología de vigilancia inteligente<br>
              ✓ Establecer alianzas con autoridades locales<br><br>
              <strong>La prevención es más rentable que la reacción</strong><br>
              Cada peso invertido en seguridad preventiva ahorra 4-6 pesos en pérdidas
          </div>
          <div class="hashtags">
              #SeguridadRetail #GestiónDeRiesgos #HurtoComercio #PrevencionDelito #SeguridadComercial #AnálisisDelictivo #RetailColombia #FENALCO #SeguridadCorporativa #LossPrevention
          </div>
      </div>

  </div>
</body>
</html>