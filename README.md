# Diargamposlidovnosti
<mxfile host="app.diagrams.net">
  <diagram id="seq1" name="Sequence Diagram">
    <mxGraphModel dx="1472" dy="812" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="2000" pageHeight="1500" math="0" shadow="0">
      <root>
        <mxCell id="0"/>
        <mxCell id="1" parent="0"/>

        <!-- Lifelines -->
        <mxCell id="admin" value="Адміністратор" style="umlLifeline" vertex="1" parent="1">
          <mxGeometry x="80" y="20" width="120" height="40" as="geometry"/>
        </mxCell>

        <mxCell id="chief" value="Керівник" style="umlLifeline" vertex="1" parent="1">
          <mxGeometry x="260" y="20" width="120" height="40" as="geometry"/>
        </mxCell>

        <mxCell id="system" value="Система АІС" style="umlLifeline" vertex="1" parent="1">
          <mxGeometry x="440" y="20" width="140" height="40" as="geometry"/>
        </mxCell>

        <mxCell id="db" value="База даних" style="umlLifeline" vertex="1" parent="1">
          <mxGeometry x="640" y="20" width="120" height="40" as="geometry"/>
        </mxCell>

        <mxCell id="journal" value="Журнал подій" style="umlLifeline" vertex="1" parent="1">
          <mxGeometry x="820" y="20" width="150" height="40" as="geometry"/>
        </mxCell>

        <mxCell id="agronom" value="Агроном" style="umlLifeline" vertex="1" parent="1">
          <mxGeometry x="1020" y="20" width="120" height="40" as="geometry"/>
        </mxCell>

        <mxCell id="engineer" value="Інженер" style="umlLifeline" vertex="1" parent="1">
          <mxGeometry x="1200" y="20" width="120" height="40" as="geometry"/>
        </mxCell>

        <mxCell id="economist" value="Економіст" style="umlLifeline" vertex="1" parent="1">
          <mxGeometry x="1380" y="20" width="120" height="40" as="geometry"/>
        </mxCell>

        <mxCell id="analytic" value="Аналітик" style="umlLifeline" vertex="1" parent="1">
          <mxGeometry x="1560" y="20" width="120" height="40" as="geometry"/>
        </mxCell>

        <!-- Messages -->
        <mxCell id="msg1" value="Вхід у систему" style="edgeStyle=entityRelationEdgeStyle;endArrow=classic" edge="1" parent="1" source="admin" target="system">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="msg2" value="Створення ролей" style="edgeStyle=entityRelationEdgeStyle;endArrow=classic" edge="1" parent="1" source="chief" target="system">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="msg3" value="Запис ролей" style="edgeStyle=entityRelationEdgeStyle;endArrow=classic" edge="1" parent="1" source="system" target="db">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="msg4" value="Повідомлення про доступ" style="edgeStyle=entityRelationEdgeStyle;endArrow=classic" edge="1" parent="1" source="system" target="agronom">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="msg5" value="" style="edgeStyle=entityRelationEdgeStyle;endArrow=classic" edge="1" parent="1" source="system" target="engineer">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="msg6" value="" style="edgeStyle=entityRelationEdgeStyle;endArrow=classic" edge="1" parent="1" source="system" target="economist">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="msg7" value="" style="edgeStyle=entityRelationEdgeStyle;endArrow=classic" edge="1" parent="1" source="system" target="analytic">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="msg8" value="Запит даних полів" style="edgeStyle=entityRelationEdgeStyle;endArrow=classic" edge="1" parent="1" source="agronom" target="system">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="msg9" value="Отримання полів" style="edgeStyle=entityRelationEdgeStyle;endArrow=classic" edge="1" parent="1" source="system" target="db">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="msg10" value="Оновлення врожайності" style="edgeStyle=entityRelationEdgeStyle;endArrow=classic" edge="1" parent="1" source="agronom" target="system">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="msg11" value="Запис у Журнал" style="edgeStyle=entityRelationEdgeStyle;endArrow=classic" edge="1" parent="1" source="system" target="journal">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="msg12" value="Запит технічних даних" style="edgeStyle=entityRelationEdgeStyle;endArrow=classic" edge="1" parent="1" source="engineer" target="system">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="msg13" value="Оновлення техстану" style="edgeStyle=entityRelationEdgeStyle;endArrow=classic" edge="1" parent="1" source="engineer" target="system">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="msg14" value="Запит фінданих" style="edgeStyle=entityRelationEdgeStyle;endArrow=classic" edge="1" parent="1" source="economist" target="system">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="msg15" value="Оновлення фінзвітності" style="edgeStyle=entityRelationEdgeStyle;endArrow=classic" edge="1" parent="1" source="economist" target="system">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="msg16" value="Запит аналітики" style="edgeStyle=entityRelationEdgeStyle;endArrow=classic" edge="1" parent="1" source="analytic" target="system">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="msg17" value="Генерація зведеного звіту" style="edgeStyle=entityRelationEdgeStyle;endArrow=classic" edge="1" parent="1" source="system" target="analytic">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
