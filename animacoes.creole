As animações podem ser de dois tipos: lineares, quando têm apenas um ponto inicial ou final ou não lineares em que tem vários pontos de controlo.
{{{
#!xml

<animations>
<!-- pode não existir qualquer nó “animation” se a cena não tiver animações -->
<!-- span é o tempo, em segundos, que a animação deve demorar →
<!-- nesta versão do formato LSF, type tem o valor “linear” hardcoded -->
      <animation id=”ss” span=”ff” type=”linear”>
            <controlpoint xx=”ff” yy=”ff” zz=”ff />
                  ...
      </animation>
<animations>
}}}