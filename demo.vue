<template>
  <div class="map-path">
    <div ref="mapRef" class="map"></div>
  </div>
</template>

<script setup lang="ts">
import { Application, Assets, Container, Graphics, Sprite, Text, Point, Texture } from 'pixi.js'
import { ref, nextTick, watch, onBeforeUnmount, PropType, onMounted, computed } from 'vue'
import chargeImg from './charge.png'
import stopImg from './stop.png'
import { PointType, BoundsType, ColorEnum } from './index.d'

const RADIUS = 12
const ARROW_SIZE = 8

const props = defineProps({
  nodes: {
    type: Array as PropType<NodeType[]>,
    required: true,
  },
})
const emit = defineEmits<{
  (event: 'change', payload: number): void
}>()

const mapRef = ref<HTMLDivElement>()
const index = ref<number>()
let app: Application
let container: Container
let initialPoints: PointType[] = [] // 原始点
let resetPoints: PointType[] = [] // 重置点--图形比例过于悬殊时的特殊处理
let scaledPoints: PointType[] = [] // 实际绘制的点
let scale = 1

let nodesContainer: Container[] = []
let pathGraphics: Graphics
let arrowGraphics: Graphics
let donePath: Graphics
let doneArrow: Graphics

let animatePath: Graphics
let animateTimer: number

let chargeTexture: Texture
let stopTexture: Texture

onMounted( () => {
  initPixi()
})

async function initPixi() {
  app = new Application()
  await app.init({ background: '#f4f4f4', antialias: true, autoDensity: true, resolution: window.devicePixelRatio, resizeTo: mapRef.value })
  mapRef.value?.appendChild(app.canvas)

  container = new Container()
  app.stage.addChild(container)

  animatePath = new Graphics({ zIndex: -4 })
  container.addChild(animatePath)

  chargeTexture = await Assets.load(chargeImg)
  stopTexture = await Assets.load(stopImg)

  initialRender()
  bindEvent()
}

const formatedNodes = computed(() => {
  if (props.nodes.length === 0) return []
  const nodes = getFormatNodes(props.nodes)
  const lastNode = nodes[nodes.length - 1]
  if (lastNode.length > 0) {
    nodes.push({ type: 'encharge', angle: lastNode.angle, length: 0 })
  }
  return nodes
})

// 监听当前节点的变化
watch(
  index,
  (newIndex, oldIndex) => {
    if (!app) return
    // 重置上次绘制
    if (oldIndex !== undefined) {
      clearStyle(oldIndex)
    }
    // 绘制已走节点和路径以及当前节点
    if (newIndex !== undefined) {
      setStyle(newIndex)
    }

    // 当前节点路径动画效果
    drawAnimatePath(newIndex)
  }
)
function setStyle(index: number) {
  for (let i = 0; i < index; i++) {
    const child = nodesContainer[i].children[0]
    if (child instanceof Graphics) {
      child.fill(ColorEnum.Green).stroke({ width: 2, color: '#ffffff' })
    }
  }
  const child = nodesContainer[index].children[0]
  if (child instanceof Graphics) {
    child.fill(ColorEnum.Blue).stroke({ width: 2, color: '#ffffff' })
  }
  nodesContainer[index].scale.set(1.25)
  nodesContainer[index].zIndex = 9

  // 绘制已走路径和箭头
  donePath = drawPath(scaledPoints.slice(0, index + 1), ColorEnum.LightGreen)
  doneArrow = drawArrows(scaledPoints.slice(0, index + 1), ColorEnum.Green)
  container.addChild(donePath, doneArrow)
}
function clearStyle(index: number) {
  for (let i = 0; i <= index; i++) {
    const child = nodesContainer[i].children[0]
    if (child instanceof Graphics) {
      child.fill(ColorEnum.Black).stroke({ width: 2, color: '#ffffff' })
    }
    if (i === index) {
      nodesContainer[index].scale.set(1)
      nodesContainer[index].zIndex = 0
    }
  }
  container.removeChild(donePath, doneArrow)
}

watch(
  () => props.nodes,
  () => {
    if (mapRef.value) {
      onReset()
    }
  }
)

const onReset = () => {
  container.removeChildren().forEach((child) => {
    child.destroy({ children: true })
  })
  animatePath = new Graphics({ zIndex: -4 })
  container.addChild(animatePath)
  initialRender()
}

function initialRender(type?: string) {
  initialPoints = getPoints(formatedNodes.value)
  resetPoints = getResetPoints(initialPoints)
  const bounds = getBounds(resetPoints)
  const { scale: initialScale, dx, dy } = getTransform(bounds)
  scale = initialScale

  scaledPoints = getScaledPoints(resetPoints, scale)
  drawMap(scaledPoints, type)

  container.position.set(container.x + dx, container.y + dy)
}
function bindEvent() {
  let isDown = false
  let lastPoint = { x: 0, y: 0 }
  app.stage.eventMode = 'static'
  app.stage.hitArea = app.screen

  app.stage.on('pointerdown', (e) => {
    isDown = true
    lastPoint = { x: e.global.x, y: e.global.y }
  })
  app.stage.on('pointermove', (e) => {
    if (isDown) {
      const dx = e.global.x - lastPoint.x
      const dy = e.global.y - lastPoint.y
      lastPoint = { x: e.global.x, y: e.global.y }

      container.position.set(container.x + dx, container.y + dy)
    }
  })
  app.stage.on('pointerup', (e) => {
    isDown = false
  })
  app.stage.on('pointerupoutside', () => {
    isDown = false
  })
  app.stage.on('wheel', (e) => {
    container.removeChild(pathGraphics, arrowGraphics, donePath, doneArrow)
    pathGraphics.destroy({ children: true })
    arrowGraphics.destroy({ children: true })

    const localPoint = container.localTransform.applyInverse(e.global)
    const curScale = e.deltaY > 0 ? 0.9 : 1 / 0.9
    const dx = e.global.x - localPoint.x * curScale
    const dy = e.global.y - localPoint.y * curScale

    scale *= curScale
    scaledPoints = getScaledPoints(resetPoints, scale)
    drawMap(scaledPoints, 'rerender')
    container.position.set(dx, dy)
  })
}
function drawMap(points: PointType[], type?: string) {
  pathGraphics = drawPath(points)
  arrowGraphics = drawArrows(points)
  drawNodes(points, type)
  container.addChild(pathGraphics, arrowGraphics)
  if (index.value !== undefined) {
      setStyle(index.value)
      // 当前节点路径动画效果
      drawAnimatePath(index.value)
  }
}
// 绘制节点
function drawNodes(points: PointType[], type?: string) {
  // 再次绘制时，相当于只是改变每个节点的位置
  if (type === 'rerender') {
    nodesContainer.forEach((graphics, i) => {
      const point = points[i]
      graphics.position.set(point.x + point.offsetX, point.y + point.offsetY)
    })
  } else {
    nodesContainer = []
    points.forEach((point, i) => {
      drawNode({ x: point.x + point.offsetX, y: point.y + point.offsetY, uid: i }, { type: point.type, text: `${i + 1}` })
    })
    // 事件--需要响应节点的点击事件
    nodesContainer.forEach((graphics, i) => {
      graphics.cursor = 'pointer'
      graphics.eventMode = 'static'
      graphics.on('pointerdown', (e) => {
        emit('change', i)
      })
    })
  }
}
function drawNode(options: { x: number; y: number; uid?: number }, types: { type: StepType; text: string }) {
  const nodeContainer = new Container({ ...options })

  if (types.type === 'encharge') {
    const charge = new Sprite(chargeTexture)
    charge.anchor.set(0.5)
    charge.position.set(0, 0)
    nodeContainer.addChild(charge)
  } else {
    const graphics = new Graphics()
    graphics.circle(0, 0, 12).fill(ColorEnum.Black).stroke({ width: 2, color: '#ffffff' })
    const nodeText = new Text({
      text: types.text,
      style: {
        fontSize: 14,
        fill: 0xffffff,
      },
    })
    nodeText.anchor.set(0.5)
    nodeContainer.addChild(graphics, nodeText)
  }

  container.addChild(nodeContainer)

  nodesContainer.push(nodeContainer)
}

function drawPath(points: PointType[], color = ColorEnum.Gray) {
  const graphics = new Graphics({ zIndex: -5 })

  graphics.moveTo(points[0].x, points[0].y)
  for (let i = 1, len = points.length; i < len; i++) {
    graphics.lineTo(points[i].x + points[i].offsetX, points[i].y + points[i].offsetY)
    graphics.stroke({ width: 14, color })
  }
  graphics.stroke({ width: 14, color })

  return graphics
}

function drawArrows(points: PointType[], color = ColorEnum.LightBlack) {
  const graphics = new Graphics({ zIndex: -1 })
  for (let i = 0, len = points.length; i < len; i++) {
    if (i < len - 1) {
      const point = points[i]
      const nextPoint = points[i + 1]
      const length = Math.sqrt(Math.pow(nextPoint.x - point.x, 2) + Math.pow(nextPoint.y - point.y, 2))
      if (length > RADIUS * 2 + ARROW_SIZE) {
        const num = Math.floor(length / (RADIUS + ARROW_SIZE))
        const arrowPoints = [...new Array(num)].map((_, i) => {
          return getArrowPoints(point, (i + 1) * (RADIUS + ARROW_SIZE))
        })
        arrowPoints.forEach((arrow) => {
          graphics.moveTo(arrow[0].x, arrow[0].y)
          graphics.lineTo(arrow[1].x, arrow[1].y)
          graphics.lineTo(arrow[2].x, arrow[2].y)
        })
      }
    }
  }
  graphics.stroke({ width: 3, color })

  return graphics
}
function drawAnimatePath(index?: number) {
  clearInterval(animateTimer)
  animatePath.clear()
  if (index !== undefined && scaledPoints.length > 1) {
    const animatePoints = getAnimatePoints(index)
    if (animatePoints.length > 1) {
      let i = 0
      animateTimer = window.setInterval(() => {
        if (i === 0) {
          animatePath.clear()
          animatePath.moveTo(animatePoints[i].x, animatePoints[i].y)
          animatePath.lineTo(animatePoints[i + 1].x, animatePoints[i + 1].y)
          animatePath.stroke({ width: 14, color: ColorEnum.LightBlue })
        } else {
          animatePath.lineTo(animatePoints[i + 1].x, animatePoints[i + 1].y)
          animatePath.stroke({ width: 14, color: ColorEnum.LightBlue })
        }
        i++
        if (i >= animatePoints.length - 1) {
          i = 0
        }
      }, 500)
    }
  }
}

function getArrowPoints(point: PointType, distance: number) {
  const radian = (point.angle / 180) * Math.PI
  const dx = Math.round(distance * Math.cos(radian))
  const dy = Math.round(distance * Math.sin(radian))
  const middlePoint = { x: point.x + dx, y: point.y - dy }
  const startRadian = Math.PI - (Math.PI * 0.25 - radian)
  const endRadian = startRadian + Math.PI * 0.5
  const startDx = Math.round(ARROW_SIZE * Math.cos(startRadian))
  const startDy = Math.round(ARROW_SIZE * Math.sin(startRadian))
  const endDx = Math.round(ARROW_SIZE * Math.cos(endRadian))
  const endDy = Math.round(ARROW_SIZE * Math.sin(endRadian))
  const startPoint = { x: middlePoint.x + startDx, y: middlePoint.y - startDy }
  const endPoint = { x: middlePoint.x + endDx, y: middlePoint.y - endDy }
  return [startPoint, middlePoint, endPoint]
}

function getScaledPoints(points: PointType[], scale = 1) {
  return points.map(({ x, y, offsetX, offsetY, ...rest }) => ({
    ...rest,
    x: Math.round(x * scale),
    y: Math.round(y * scale),
    offsetX: Math.round(Math.max(Math.min(offsetX * scale, RADIUS), RADIUS * -1)),
    offsetY: Math.round(Math.max(Math.min(offsetY * scale, RADIUS), RADIUS * -1)),
  }))
}
function getTransform(bounds: BoundsType) {
  const { width, height } = app.screen.getBounds() // global
  const { maxX, maxY, minX, minY } = bounds // local

  const scale = Math.min((width - RADIUS * 2) / Math.max(maxX - minX, 0.1), (height - RADIUS * 2) / Math.max(maxY - minY, 0.1))

  // 局部坐标转全局坐标
  const globalMaxPoint = container.localTransform.apply(new Point(maxX * scale, maxY * scale))
  const globalMinPoint = container.localTransform.apply(new Point(minX * scale, minY * scale))
  // 中心点差值
  const dx = Math.round(width / 2 - (globalMaxPoint.x + globalMinPoint.x) / 2)
  const dy = Math.round(height / 2 - (globalMaxPoint.y + globalMinPoint.y) / 2)

  return { scale, dx, dy }
}

function getPoints(nodes: ReturnType<typeof getFormatNodes>, scale = 1): PointType[] {
  const points: PointType[] = []
  nodes.forEach((node, i) => {
    const point = { type: node.type, x: 0, y: 0, offsetX: 0, offsetY: 0, angle: 0 }
    if (i === 0) {
      point.angle = node.angle ?? 0
    } else {
      const prevNode = nodes[i - 1]
      const prevPoint = points[i - 1]
      point.x = prevPoint.x + Math.round((prevNode.length ?? 0) * scale * Math.cos((prevPoint.angle / 180) * Math.PI))
      point.y = prevPoint.y - Math.round((prevNode.length ?? 0) * scale * Math.sin((prevPoint.angle / 180) * Math.PI))

      if (prevNode.type === 'turn') {
        point.offsetX = Math.round(Math.min((node.length ?? 0) / 2, RADIUS) * Math.cos((prevPoint.angle / 180) * Math.PI))
        point.offsetY = -Math.round(Math.min((node.length ?? 0) / 2, RADIUS) * Math.sin((prevPoint.angle / 180) * Math.PI))
      }

      point.angle = node.angle ?? 0
    }
    points.push(point)
  })
  return points
}

// 生成不连续的转向节点
function getFormatNodes(nodes: NodeType[]) {
  return nodes.map((node) => {
    return {
      type: node.type,
      length: Math.round(Math.random() * 20) + 10,
      angle: Math.round(Math.random() * 360),
    }
  })
}

function getBounds(points: PointType[]) {
  let minX = 0
  let minY = 0
  let maxX = 0
  let maxY = 0
  points.forEach(({ x, y }) => {
    if (x < minX) {
      minX = x
    } else if (x > maxX) {
      maxX = x
    }
    if (y < minY) {
      minY = y
    } else if (y > maxY) {
      maxY = y
    }
  })
  return {
    minX,
    minY,
    maxX,
    maxY,
  }
}
function getAnimatePoints(index: number) {
  const startPoint = scaledPoints[index]
  const endPoint = scaledPoints[index + 1]
  if (!endPoint) return []
  const length = Math.round(Math.sqrt((endPoint.x - startPoint.x) ** 2 + (endPoint.y - startPoint.y) ** 2))
  const stepLength = RADIUS + ARROW_SIZE
  if (length < stepLength) return []
  const points = [startPoint]
  let i = 0
  let remainingLength = length
  while (remainingLength > stepLength) {
    const nextPoint = {
      x: points[i].x + Math.round(Math.cos((startPoint.angle / 180) * Math.PI) * stepLength),
      y: points[i].y - Math.round(Math.sin((startPoint.angle / 180) * Math.PI) * stepLength),
      offsetX: 0,
      offsetY: 0,
      angle: startPoint.angle,
      type: startPoint.type,
    }
    points.push(nextPoint)

    i++
    remainingLength -= stepLength
  }
  points.push(endPoint)

  return points
}
function getResetPoints(points: PointType[]) {
  const { maxX, maxY, minX, minY } = getBounds(points)
  const { width, height } = mapRef.value?.getBoundingClientRect() as DOMRect
  const canvasAspectRatio = width / height
  const mapAspectRatio = maxX === minX || maxY === minY ? 1 : (maxX - minX) / (maxY - minY)

  if ((canvasAspectRatio > 1 && mapAspectRatio > canvasAspectRatio * 10) || (canvasAspectRatio < 1 && mapAspectRatio > (1 / canvasAspectRatio) * 5)) {
    let maxLength = 0
    let ratio = 1
    formatedNodes.value.forEach((node) => {
      const radian = (node.angle / 180) * Math.PI
      const nodeLength = Math.abs(Math.cos(radian) * node.length)
      if (nodeLength > maxLength) {
        maxLength = nodeLength
      }
    })
    if (maxLength > width) {
      ratio = width / maxLength
    } else {
      ratio = 0.5
    }
    const resetNodes = formatedNodes.value.map((node) => {
      const radian = (node.angle / 180) * Math.PI
      const x = Math.cos(radian) * node.length * ratio
      const y = Math.sin(radian) * node.length
      return { ...node, length: Math.round(Math.sqrt(x * x + y * y)) }
    })
    return getPoints(resetNodes)
  }
  if ((canvasAspectRatio > 1 && mapAspectRatio < 1 / canvasAspectRatio / 5) || (canvasAspectRatio < 1 && mapAspectRatio < canvasAspectRatio / 10)) {
    let maxLength = 0
    let ratio = 1
    formatedNodes.value.forEach((node) => {
      const radian = (node.angle / 180) * Math.PI
      const nodeLength = Math.abs(Math.sin(radian) * node.length)
      if (nodeLength > maxLength) {
        maxLength = nodeLength
      }
    })
    if (maxLength > height) {
      ratio = height / maxLength
    } else {
      ratio = 0.5
    }
    const resetNodes = formatedNodes.value.map((node) => {
      const radian = (node.angle / 180) * Math.PI
      const x = Math.cos(radian) * node.length
      const y = Math.sin(radian) * node.length * ratio
      return { ...node, length: Math.round(Math.sqrt(x * x + y * y)) }
    })
    return getPoints(resetNodes)
  }
  return points
}

onBeforeUnmount(() => {
  app?.destroy()
  clearInterval(animateTimer)
})
</script>

<style scoped lang="less">
.map-path {
  width: 100%;
  height: 100%;
  position: relative;
  overflow: hidden;
}
.map {
  width: 100%;
  height: calc(100% - 50px);
  background-color: #f5f5f5;
  border-radius: 10px;
}
.tips {
  display: flex;
  padding: 0 16px;
  .tip {
    display: flex;
    align-items: center;
    & + .tip {
      margin-left: 32px;
    }
    .text {
      color: #8a8a8a;
      font-size: 13px;
      margin-left: 8px;
    }
  }
}
.actions {
  position: absolute;
  right: 0;
  bottom: 60px;
  display: flex;
  .action {
    width: 48px;
    height: 48px;
    border-radius: 9px;
    display: flex;
    justify-content: center;
    align-items: center;
    cursor: pointer;
    background-color: #fff;
    margin-right: 16px;
  }
}
.footer {
  position: absolute;
  left: 50%;
  bottom: 56px;
  transform: translateX(-50%);
  display: flex;
  .btn {
    min-width: 68px;
    padding: 0 4px;
    height: 36px;
    line-height: 36px;
    font-size: 16px;
    text-align: center;
    border-radius: 5px;
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.3);
    background-color: #fff;
    cursor: pointer;
    &:not(:last-child) {
      margin-right: 12px;
    }
    &.save {
      color: #fff;
      background-color: rgb(var(--primary-6));
    }
  }
}
</style>
